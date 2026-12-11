---
name: whydah-statisticsdashboard-timezone-date-keys
description: Explains the two independent Europe/Oslo ZoneId sources (DailyStatus vs StatusService), the "yyyy-MM-dd" / "yyyy-MM-dd:HH" string keys used for daily/hourly rollup maps, and the day-boundary reset and backfill logic built on them. Use when touching ZoneId/ZonedDateTime handling, date/hour string formatting, TreeMap key construction in DailyStatus/StatusService, or debugging stats that reset at the wrong moment or historical days that pick up extra hour buckets.
---

# Timezone and date-key handling in StatisticsDashboard

Two files own all date/time logic: `StatusService.java` (polling, day-rollover, key
generation) and `DailyStatus.java` (per-day hour-bucket pre-fill). They each define their
**own** `ZoneId` and `DateTimeFormatter` — there is no shared constant.

## Two separate ZoneId configs that can silently diverge

- `StatusService` (`src/main/java/no/cantara/tools/stats/status/StatusService.java:71-75`):
  `appZoneId` is an **instance** field, (re-)assigned in the constructor from
  `ApplicationProperties.getInstance().get("app.stats.timezone", "Europe/Oslo")`.
- `DailyStatus` (`src/main/java/no/cantara/tools/stats/domain/DailyStatus.java:17-22`):
  `APP_ZONE_ID` is a `static final` field, computed **once at class-load** from
  `System.getProperty("app.stats.timezone", "Europe/Oslo")` — a plain JVM system property,
  not the `no.cantara.config.ApplicationProperties` config source `StatusService` uses.

`application.properties` sets `app.stats.timezone=Europe/Oslo` (`src/main/resources/application.properties:5`),
which `ApplicationProperties` will pick up for `StatusService`. Nothing in this repo sets the
equivalent `-Dapp.stats.timezone=...` JVM system property, so unless `no.cantara.config`
internally mirrors config values into system properties (it's an external dependency — not
in this repo — so check that before assuming either way), `DailyStatus.APP_ZONE_ID` is in
practice always the hard-coded `"Europe/Oslo"` default, while `StatusService.appZoneId`
tracks whatever the config file says. If you ever change `app.stats.timezone` to something
other than Europe/Oslo, verify both call sites actually move, not just `StatusService`'s.

Both classes build their own `DateTimeFormatter.ofPattern(...).withZone(...)` from their own
zone instead of sharing one — e.g. `DailyStatus`'s `simpleHourFormatter` (pattern
`"yyyy-MM-dd:HH"`) duplicates `StatusService.simpleHourFormatter`/`hourformat`
(`StatusService.java:52-53,59,75`) byte-for-byte as a string literal. If the key format ever
changes, it has to change in both places.

## Date/hour strings as TreeMap keys — and why that's load-bearing

`dailyStatusMap`, `hourlyStatusMap`, `lastHourUpdatedStatusCache` (all in `StatusService`) and
`hourlyStatusTreeMap` (in `DailyStatus`) are all `TreeMap<String, ...>` keyed by
`"yyyy-MM-dd"` or `"yyyy-MM-dd:HH"` strings. Because both components are zero-padded
(`dd`, `HH`), **lexicographic `String` order equals chronological order** — that's the whole
reason a `TreeMap` of strings works as a time-ordered structure. This is relied on directly
in the history-trimming loop in the `StatusService` constructor's scheduled task
(`StatusService.java:137-142`):

```java
int numberToRemove = dailyStatusMap.size() - maxHistory - 1;
while (numberToRemove > 0) {
    Entry<String, DailyStatus> en = dailyStatusMap.pollFirstEntry();
    ...
}
```

`pollFirstEntry()` only evicts the oldest day correctly because the keys sort the same way
both lexicographically and chronologically. Don't introduce a differently-formatted date key
(e.g. non-padded hour, different separator, locale-dependent month name) anywhere that feeds
these maps — it breaks eviction and cross-map hour lookups silently, not with an exception.

## Day-boundary reset in StatusService

`getStartOfDay()` (`StatusService.java:169-171`) computes start-of-day correctly for the
configured zone: `ZonedDateTime.now(appZoneId).with(LocalTime.MIDNIGHT)` — `with()` only
replaces the time-of-day fields, keeping the zone-correct date, so this is safe even near a
DST transition (Europe/Oslo doesn't transition at midnight).

The rollover check (`getUserSessionStatusForToday()`, `StatusService.java:196-197`):

```java
if (lastUpdatedStatusCache.getStarttime_of_today() == null
    || lastUpdatedStatusCache.getStarttime_of_today().plusDays(1).isBefore(ZonedDateTime.now(appZoneId))) {
    // reset caches, start a new DailyStatus for today
}
```

resets `lastUpdatedStatusCache`, `recentStatus`, and starts a fresh `DailyStatus` entry once
more than 24h has elapsed since the last recorded start-of-day — this is the only place a new
day's entry gets created in `dailyStatusMap`. Date equality elsewhere (e.g.
`todayString.equalsIgnoreCase(activityDateString)` in `getUserSessionStatusDataFromActivityStatistics`
and `getUserApplicationStatisticsDataFromActivityStatistics`) is done by **comparing the
formatted date string**, not by comparing `ZonedDateTime`/`Instant` values — so any activity
whose `startTime` epoch-millis falls on a different Oslo-local calendar day than "now" is
silently excluded from the current day's counters, including activity that's in the future or
the past relative to `appZoneId`'s current date, which is correct behavior but easy to
misread as an off-by-one if you reason about it in UTC.

## `DailyStatus.fillHourlyTreeMap` back-fills using "now", not the map's own day

`fillHourlyTreeMap` (`DailyStatus.java:102-116`) pre-populates all 24 hour buckets for
**whichever day `ZonedDateTime.now(APP_ZONE_ID)` currently is** — it has no idea which
calendar day the `DailyStatus` instance it's running on actually represents:

```java
String currentHour = simpleHourFormatter.format(ZonedDateTime.now(APP_ZONE_ID));
int length = currentHour.length();
for (int n = 0; n < 24; n++) {
    String loopHour = (n < 10)
        ? currentHour.substring(0, length - 2) + "0" + n
        : currentHour.substring(0, length - 2) + n;
    treeMap.computeIfAbsent(loopHour, k -> new HourlyStatus());
}
```

This is called from both `getHourlyStatusTreeMap()` and `setHourlyStatusTreeMap()` — i.e. on
every read AND every write. `getHourlyStatusTreeMap()` is a plain JavaBean getter, which means
**Jackson calls it during serialization**: `StatusService.storeMap()` runs
`mapper.writerWithDefaultPrettyPrinter().writeValueAsString(dailyStatusMap)` once a minute via
the scheduled task, serializing every `DailyStatus` currently in `dailyStatusMap` — including
up to `app.stats.keep-history-in-days` (default 7) **historical** days, not just today's. Each
of those calls `fillHourlyTreeMap` on the historical `DailyStatus` object too, injecting
*today's* 24 hour-keys into a map that's supposed to hold that historical day's hours. The
`computeIfAbsent` makes this idempotent per minute (no unbounded growth — at most 24 stray
keys per historical day), but it does mean every retained historical `DailyStatus.hourlyStatusTreeMap`
ends up permanently polluted with today's hour buckets once any serialization happens while
that record is still in `dailyStatusMap`. If you're debugging why an old day's hourly map has
hours that don't belong to that day, this is why — and it's a mutation of the live in-memory
object, not just a serialization artifact, since `fillHourlyTreeMap` writes straight into the
`treeMap` passed to it.

The hour-substring trick (`currentHour.substring(0, length - 2) + ...`) also hard-codes the
assumption that the formatted string's last two characters are the zero-padded hour — it will
silently produce garbage keys (not an exception) if `simpleHourFormatter`'s pattern is ever
changed to something where that's no longer true.

## `last_updated` field-initializer defaults use the JVM default zone, not appZoneId

`UserSessionStatus.last_updated` and `UserApplicationStatistics.last_updated` both declare
`private ZonedDateTime last_updated = ZonedDateTime.now();` as a field initializer
(`UserSessionStatus.java:21`, `UserApplicationStatistics.java:27`) — that's `ZoneId.systemDefault()`,
not `appZoneId`/`APP_ZONE_ID`. `UserApplicationStatistics` additionally overrides the getter
to fall back to the same system-default `ZonedDateTime.now()` if the field is ever null
(`UserApplicationStatistics.java:32-38`):

```java
public ZonedDateTime getLast_updated() {
    if (last_updated != null) {
        return last_updated;
    }
    last_updated = ZonedDateTime.now();   // not ZonedDateTime.now(appZoneId)
    return last_updated;
}
```

In normal operation every real code path explicitly calls `setLast_updated(ZonedDateTime.now(appZoneId))`
(or `APP_ZONE_ID` in `DailyStatus`) right after construction, so this default is rarely
observed. But it's a live trap if a new code path constructs either object and reads
`last_updated` before explicitly setting it, and the JVM's default timezone isn't Oslo (e.g. a
container started with `TZ=UTC`): you'd get a UTC-zoned timestamp sitting next to otherwise
all-Oslo-zoned timestamps in the same JSON payload, with no error to flag it. Both
`@JsonFormat(shape = JsonFormat.Shape.STRING, pattern = "yyyy-MM-dd'T'HH:mm:ss.SSSXXX")`
annotations preserve whatever offset is actually in the `ZonedDateTime`, so this would show up
as a correct-looking but zone-inconsistent timestamp, not a parse error.
