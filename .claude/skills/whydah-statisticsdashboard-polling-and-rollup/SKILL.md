---
name: whydah-statisticsdashboard-polling-and-rollup
description: Explains StatusService's bounded incremental polling against the Statistics Service (MAX_POLL_WINDOW_MS, starttime/endtime pagination, the lasttime_requested cursor) and how polled activity rolls up into the daily/hourly TreeMap structures. Use when touching StatusService.getUserSessionStatusForToday(), its poll-window math, the dailyStatusMap/hourlyStatusTreeMap rollup, or when debugging a restart that re-fetches too much (OOM / 1M-row) or too little (stuck counters) data.
---

# StatusService polling window and daily/hourly rollup

`StatusService` (`src/main/java/no/cantara/tools/stats/status/StatusService.java`) polls the
Statistics Service for `userSessionAccess` / `userCreated` / `userDeleted` / `userSessionVerification`
activity once a minute and folds it into two in-memory TreeMaps that get persisted to
`data/dailyStatusMap.json`. This skill covers the polling contract and the rollup shape —
not the overall service architecture (see `cantara-whydah` / `whydah-support-services` for that).

## Why the polling is windowed, not "since midnight"

Fetching the whole day in one request from the Statistics Service returned ~1M rows, timed out
client-side, and was then retried every minute — a self-inflicted DoS after any restart. The fix
(`StatusService.java:62-64`, `181-183`):

```java
static final long MAX_POLL_WINDOW_MS = 30 * 60 * 1000L;
...
static long pollWindowEnd(long start, long now) {
    return Math.min(now, start + MAX_POLL_WINDOW_MS);
}
```

Each scheduled tick (`scheduler.scheduleAtFixedRate(..., 1, 1, TimeUnit.MINUTES)`, set up in the
constructor) advances the window by at most 30 minutes. So after a restart at, say, 02:00, catch-up
from midnight takes ~4 scheduled ticks (4 wall-clock minutes), each pulling a ≤30-minute slice,
instead of one 2-hour/1M-row request. `StatusServiceTest.testPollWindowIsBoundedWhileCatchingUp`
covers exactly this with `pollWindowEnd` directly (it's `static` so the test doesn't need a full poll
cycle).

## The start/end cursor

In `getUserSessionStatusForToday()` (`StatusService.java:216-221`):

```java
String starttime_param = String.valueOf(lastUpdatedStatusCache.getStarttime_of_today().toInstant().toEpochMilli());
if (lastUpdatedStatusCache.getLasttime_requested() != 0) {
    starttime_param = String.valueOf(lastUpdatedStatusCache.getLasttime_requested() + 1);
}
endtime_pram = String.valueOf(pollWindowEnd(Long.parseLong(starttime_param), Instant.now().toEpochMilli()));
```

- `starttime_param` is either the start of today (first poll after a day/restart reset) or
  `lasttime_requested + 1` — one millisecond past the last successfully processed point, so
  the boundary record isn't re-fetched.
- `lasttime_requested` is NOT set from the window you asked for — it's set from what the
  **remote service actually reported back**: `lastUpdatedStatusCache.setLasttime_requested(stats.getEndTime())`
  in `getUserSessionStatusDataFromActivityStatistics` (`StatusService.java:517`). If the Statistics
  Service ever returns a smaller window than requested, the cursor still advances correctly from its
  real answer, not your request.
- `endtime_pram` (note the misspelling — it's the real field name, `public static String`,
  `StatusService.java:38`) is only ever a scratch/debug value; the persisted cursor is
  `lasttime_requested`, not `endtime_pram`.

The HTTP call uses camelCase query params:

```java
Unirest.get(report_service + "/observe/statistics/all/usersession")
    .queryString("startTime", starttime_param)
    .queryString("endTime", endtime_pram)
```

**Gotcha:** the comment right above this in the code is load-bearing — the downstream Valuereporter
reads exactly `startTime`/`endTime` (camelCase) and silently ignores unknown parameter names,
falling back to the last 24h of data. Renaming or re-casing these params doesn't error; it quietly
reintroduces the original 1M-row/OOM failure mode with no test catching it (there's no test that
asserts on the actual query-string keys sent to Unirest).

## Session-action double counting is intentional-ish, not a bug to "fix"

`getUserSessionStatusDataFromActivityStatistics` increments
`total_number_of_session_actions_this_day` on both `userSessionAccess` and
`userSessionVerification` events, with the comment `// increase session activity count - may count
twice...` (`StatusService.java:494`, `501`). If you're asked to dedupe this, confirm with whoever
owns the dashboard numbers first — the existing test
(`StatusServiceTest.testSessionActionsAccumulateAcrossIncrementalPolls`) locks in the current
accumulate-across-polls behavior, including the double count from one access + one verification
event per delta.

## Static state spans the whole process — tests rely on this

`lastUpdatedStatusCache`, `dailyStatusMap`, `hourlyStatusMap`, `lastHourUpdatedStatusCache`,
`recentStatus`, and `bootstrap` are all `private static` fields on `StatusService`
(`StatusService.java:54, 61, 65-68`), not instance fields — every `new StatusService()` (including
one per test, and one per `StatusResource`) shares the same poll cursor and accumulated sets.
`StatusServiceTest` calls this out explicitly: *"the cache is static and shared with other tests, so
compare the two polls rather than absolute values"*. If you add a test here, diff two calls rather
than asserting on absolute totals, or you'll get order-dependent failures.

`bootstrap` in particular is a one-shot flag for the whole JVM lifetime (set `true` at class load,
flipped to `false` the first time `updateHourlyStatus()` runs), used to decide whether a restart's
first hourly figure should be added on top of a stale persisted value or simply overwritten
(`StatusService.java:306-327`). It never resets back to `true` except on process restart.

## Two parallel hourly maps — only one is externally visible

There are two hourly TreeMaps and they're easy to confuse:

- `StatusService.hourlyStatusMap` (`StatusService.java:68`) — write-mostly scratch map, only read
  back by `updateHourlyStatus()` itself (`get`/`put` on the same key, `StatusService.java:277, 291`).
  Nothing outside `StatusService` reads it.
- `DailyStatus.hourlyStatusTreeMap` (`DailyStatus.java:27`) — set via
  `dailyStatus.setHourlyStatus(currentHour, hourlyStatus)` (`StatusService.java:273`), and it's
  **this** map that's actually served: `StatusResource.showUserSessionStatus` returns
  `statusService.getRecentStatusMap()`, i.e. the whole `dailyStatusMap`, and each `DailyStatus` in
  it carries its own `hourlyStatusTreeMap`. That's what's persisted to
  `data/dailyStatusMap.json` and what the frontend actually consumes.

If an hourly figure looks wrong on the dashboard, check `DailyStatus.hourlyStatusTreeMap`'s content,
not `StatusService.hourlyStatusMap`.

## `DailyStatus.fillHourlyTreeMap` backfills *today's* hours, not the map's own day

`getHourlyStatusTreeMap()` / `setHourlyStatusTreeMap()` both call `fillHourlyTreeMap`
(`DailyStatus.java:89-100`), which always derives its 24 hour-keys from
`ZonedDateTime.now(APP_ZONE_ID)` — i.e. *today's* date, regardless of which day's `DailyStatus`
object you called it on:

```java
String currentHour = simpleHourFormatter.format(ZonedDateTime.now(APP_ZONE_ID));
...
for (int n = 0; n < 24; n++) { ... treeMap.computeIfAbsent(loopHour, k -> new HourlyStatus()); }
```

So calling `getHourlyStatusTreeMap()` on a **past** day's `DailyStatus` (pulled from
`dailyStatusMap` after rollover, e.g. while building a history view) will pad it with 24 empty
`"<today's-date>:00"`…`"<today's-date>:23"` keys mixed in alongside that day's real
`"<that-day>:HH"` entries, rather than filling gaps for its own date. Anyone adding a
multi-day/history endpoint on top of `dailyStatusMap` should be aware the hourly map isn't
self-contained per day the way `dailyStatusMap`'s own top-level keys are.

## Daily rollover and retention

- Rollover detection: `lastUpdatedStatusCache.getStarttime_of_today() == null ||
  starttime_of_today.plusDays(1).isBefore(now)` (`StatusService.java:196-197`) — this resets
  `recentStatus` and `lastUpdatedStatusCache` (so the poll cursor restarts at the new day's
  midnight) and seeds a fresh `DailyStatus` keyed by the new date string in `dailyStatusMap`.
- Retention: after every poll, `app.stats.keep-history-in-days` (default 7) controls how many
  `dailyStatusMap.pollFirstEntry()` calls prune the oldest day(s) (`StatusService.java:136-142`).
  Since `dailyStatusMap` is a `TreeMap<String, DailyStatus>` keyed by `yyyy-MM-dd`, `pollFirstEntry`
  reliably removes the oldest date — but only as long as the date-string keys sort correctly, i.e.
  don't change `dateformat` away from a lexically-sortable `yyyy-MM-dd`.
- Raw activity retention per day is capped separately: `DailyStatus.addActivityStatistics` keeps
  only the last 100 `UserSessionActivity` entries per day (`DailyStatus.java:67-83`), and
  `getActivityStatistics()` re-trims to the last 100 if it ever finds more than 200 (`DailyStatus.java:49-61`) —
  this is unrelated to the `keep-history-in-days` day-count retention above and bounds memory per
  `DailyStatus` object, not the number of days kept.

## Scheduler survives thrown `Error`s on purpose

The scheduled poll's `run()` catches `Throwable`, not `Exception` (`StatusService.java:132-152`),
with an explicit comment: `scheduleAtFixedRate` cancels the recurring task on *any* uncaught
throwable, and an uncaught `Error` (e.g. `OutOfMemoryError`) would silently kill the scheduler while
the JVM keeps serving stale HTTP — this happened in prod on 2026-04-11. Don't narrow this back to
`catch (Exception e)` even though that looks like the "cleaner" fix.
