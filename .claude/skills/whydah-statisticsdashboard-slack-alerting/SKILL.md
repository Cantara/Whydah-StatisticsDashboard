---
name: whydah-statisticsdashboard-slack-alerting
description: Explains the NotificationService/SlackNotificationClient alerting subsystem — the per-service alarm/warning state maps, idempotent re-notify suppression, file-backed state persistence under ./logs/, the throttled async Slack-send queue thread, and the hardcoded "simulator" service-name filter. Use when touching alarm/warning logic in NotificationService.java or SlackNotificationClient.java, debugging duplicate or missing Slack alerts, or wiring a new caller into sendAlarm/sendWarning/clearService.
---

# NotificationService / SlackNotificationClient alerting

Two classes in `src/main/java/no/cantara/tools/stats/notifications/`:
`NotificationService` (state machine + file persistence) and
`SlackNotificationClient` (async throttled Slack sender). As of this writing
**nothing in `src/main` calls `sendAlarm`/`sendWarning`/`clearService`** — the
only caller is `NotificationServiceTest`. If you're asked to wire alerting into
the stats polling, this is the subsystem to call into, and there is no existing
production call site to copy from.

## State machine: alarmMap / warningMap

`NotificationService` keeps two `ConcurrentHashMap<String,String>` fields,
`warningMap` and `alarmMap`, keyed by service name, value = last message sent.

- **Re-notify suppression is message-based, not state-based.** `sendAlarm`/
  `sendWarning` only actually send (and persist) when the incoming message
  differs from what's already in the map (`!alarmMessage.equalsIgnoreCase(alarmMap.get(service))`).
  Call `sendAlarm("svc", "down")` ten times in a row with the same string and
  Slack fires once. Call it with a message that changes every time (e.g. you
  embed a timestamp or counter in the message you pass in) and it fires every
  time — the dedup has no cooldown/TTL, it's pure equality-on-last-message.
- **`sendAlarm` has a latent bug**: its guard is `alarmMap.get(service) == null | !alarmMessage...`
  — single `|` not `||`. Both sides are booleans so it's harmless here (no
  short-circuit needed, no side effects in either operand), but it's not the
  `||` used in `sendWarning`'s equivalent check. Don't copy this line as a
  pattern elsewhere.
- **Alarm clears implicitly on warning.** `sendWarning` checks `if (alarmMap.get(service) != null)` and
  calls `notificationClient.clearSlackAlarm(...)` — recovering to "warning"
  state auto-clears a prior alarm for that service. There's no equivalent
  "warning clears on alarm" — going from warning straight to alarm leaves the
  warning map entry stale until someone calls `clearService`.
  `clearService(service)` clears both maps unconditionally, each gated on the
  map actually containing the service.

## File persistence — read this before changing paths

Three fixed relative paths, all under `./logs/` (relative to process CWD, not
configurable):
- `./logs/service-notification-alarms.log` — human-readable append log
- `./logs/service-notification-warnings.log` — same, for warnings
- `./logs/service-notification-mapname.json` — **not a real filename**: both
  `storeNotificationStateMaps`/`restoreNotificationStateMaps` do
  `notificationStateFilename.replace("mapname", "warning")` and
  `.replace("mapname", "alarm")` to derive the two actual JSON files
  (`service-notification-warning.json`, `service-notification-alarm.json`).
  Grepping for `service-notification-mapname.json` on disk will never find
  anything — it only exists as the string template.
- **Lazy restore, once:** state is only loaded from disk on the *first* call to
  `sendWarning` or `sendAlarm` (`loadedStateFromFile` guard), not in the
  constructor. If you construct a `NotificationService` and only ever call
  `clearService`, it never restores and never had anything to clear.
- **Save is best-effort and conditional on size:** `storeNotificationStateMaps`
  only writes the warning JSON `if (warningMap.size() > 0)` and the alarm JSON
  `if (alarmMap.size() > 0)` — clearing a service to empty does NOT rewrite the
  JSON file to reflect the removal; the on-disk map can go stale/wrong relative
  to the in-memory map once everything clears. There's no `storeNotificationStateMaps()`
  call inside `clearService` at all.
- **Not thread-safe despite `ConcurrentHashMap`.** The class javadoc says so
  explicitly: "Either use a single thread for all calls to this service, or
  synchronize externally." The maps being concurrent only protects the maps
  themselves, not the read-modify-write + file-append sequence in
  `sendAlarm`/`sendWarning`, which can interleave across threads.

## SlackNotificationClient: queue, throttle, and the emoji contract

- Construction immediately starts a background thread
  (`new Thread(this, "slack-notification-client")`) — there is no lazy-start,
  every `NotificationService` instance spins up a live sender thread even in
  tests (see `test_override.properties`: `slack_alerting_enabled=false` is
  what actually suppresses sends, not the thread not existing).
- All four notify/clear calls (`notifySlackAlarm`, `clearSlackAlarm`,
  `notifySlackWarning`, `clearSlackWarning`) just enqueue a `SlackMessageEvent`
  onto an unbounded `LinkedBlockingQueue` and return immediately — callers
  never block on the actual Slack HTTP call.
- The worker loop throttles to a hardcoded minimum **500ms between sends**
  (`MIN_INTERVAL_BETWEEN_SENDS_MS`), computed from wall-clock `System.currentTimeMillis()`
  with a `Math.max(0, ...)` guard against clock skew producing a negative
  sleep. This is a global throttle across alarms and warnings combined, not
  per-channel.
- `shutdown()` sets `shouldRun=false` and pushes a poison-pill event with all
  three fields `null`; the loop's `event != null && event.slackSender != null`
  check is what makes the poison pill a no-op send instead of an NPE.
- **The "simulator" filter lives in the client, not the service.** All four
  `doNotifySlack*`/`doClearSlack*` methods guard on
  `!service.toLowerCase().contains("simulator")` — any service name containing
  "simulator" (any case, anywhere in the string, e.g. `load-test-simulator-3`)
  is silently swallowed *after* `NotificationService` has already written it
  to the state maps and the `.log` files. If you're debugging "why didn't this
  alert fire in Slack" for a service with "simulator" in its name, check here
  first — the log files and state JSON will show it fired; Slack won't.
- Emoji constants are part of the message contract if you're asserting on
  exact text in a test: `SLACK_ALERT_EMOJI = ":no_entry:"`,
  `SLACK_WARNING_EMOJI = ":warning:"`, `SLACK_REVIVED_EMOJI = ":green_heart:"`
  (used for both alarm-clear and warning-clear messages — there's only one
  "revived" emoji, not separate ones per severity).

## Config keys (read via `ApplicationProperties`)

`slack_alerting_enabled`, `slack_token`, `slack_alarm_channel`,
`slack_warning_channel`. `test_override.properties` sets
`slack_alerting_enabled=false`, `slack_token=null`, both channels to `#random`
— so unit tests never actually hit the Slack API regardless of the
"simulator" filter.
