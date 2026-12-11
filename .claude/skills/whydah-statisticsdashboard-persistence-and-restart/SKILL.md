---
name: whydah-statisticsdashboard-persistence-and-restart
description: Explains how StatusService persists daily stats to data/dailyStatusMap.json, the TreeMap-to-HashMap fallback deserialization path, and which of its static in-memory caches do (and do not) survive a JVM restart. Use this when debugging stats that reset to zero after a deploy/restart, when touching StatusService's readMap/storeMap, or when a StatusServiceTest fails/passes inconsistently depending on test order.
---

# StatusService persistence and restart semantics

All logic lives in `src/main/java/no/cantara/tools/stats/status/StatusService.java`.
`StatusResource` (`src/main/java/no/cantara/tools/stats/status/StatusResource.java:39`)
creates exactly **one** `StatusService` per server lifetime (`Main.java:47` constructs a single
`StatusResource`, registered once as a Helidon `Service`), so in production this is a true
singleton — the "survives a restart" question only matters at JVM start/stop, not per-request.

## What actually gets written to disk

Only `dailyStatusMap` (`TreeMap<String, DailyStatus>`, keyed by `yyyy-MM-dd`) is persisted, to
`data/dailyStatusMap.json` (`StatusService.MAPFILENAME`, line 37). The path is relative to the
process's working directory — `Files.createDirectories(Path.of("data"))` runs in the constructor,
so if you run the jar from a different cwd you silently get a fresh, empty `data/` dir rather than
an error. `data/` is gitignored at the repo root.

`storeMap()` (line 538) is only called from the 1-minute scheduler tick in the constructor, right
after pruning old days — there is **no shutdown hook**, so up to ~1 minute of the most recent
poll can be lost on an unclean stop. The write itself is `Files.writeString(path, json, ...)`:
truncate-and-rewrite, not write-to-temp-then-rename. A kill mid-write can leave truncated/invalid
JSON on disk (not verified against a real crash, but follows from the `Files.writeString` API) —
see the fallback behavior below for what that does on the next startup.

## `readMap()`'s TreeMap -> HashMap fallback (lines 550-575)

```java
public TreeMap<String, DailyStatus> readMap() {
    try {
        TypeReference<TreeMap<String, DailyStatus>> typeRef = ...;
        return mapper.readValue(new File(MAPFILENAME), typeRef);
    } catch (FileNotFoundException e) { logger.error("File not found", e); }
    catch (IOException e) { logger.error("Error initializing stream", e); }

    // fallback
    try {
        TypeReference<HashMap<String, DailyStatus>> typeRef = ...;
        Map<String, DailyStatus> dailyStatusMap = mapper.readValue(new File(MAPFILENAME), typeRef);
        return new TreeMap<>(dailyStatusMap);
    } catch (FileNotFoundException e) { logger.error("File not found", e); }
    catch (IOException e) { logger.error("Error initializing stream", e); }

    return null;
}
```

Both `catch` blocks on both attempts handle the same exception family (`JsonMappingException`/
`JsonParseException` are `IOException` subtypes, same as `FileNotFoundException`), so **any**
deserialization failure — missing file, truncated/corrupt JSON, a shape Jackson can't map — is
swallowed on *both* attempts and `readMap()` returns `null`. The caller (constructor, line 106)
only checks for `null`; there's no way to tell "no file yet" apart from "file exists but is
corrupt" from the logs alone except by diffing the two log lines each attempt prints.

**On a fresh install with no file yet, this logs 2 "File not found" lines per `readMap()` call**
(one from the TreeMap attempt, one from the HashMap fallback) — and the constructor calls
`readMap()` **twice** (line 106 `if (readMap() != null)`, then line 107
`dailyStatusMap = readMap()`), so a totally fresh boot prints 4 "File not found" errors, and on a
populated file it parses+deserializes the whole file from disk twice at startup. Not a correctness
bug (the second call wins), just a real inefficiency/log-noise trap if you go looking for why
startup logs 4 errors for what looks like one missing file.

## The restart-resets-today's-counts-to-zero behavior (verified by reading the code, not by running it)

The daily counters (`UserSessionStatusCache` — `logins`, `registered_users`, `deleted_users`,
`starttime_of_today`, `lasttime_requested`) held in the **static** field `lastUpdatedStatusCache`
are *not* persisted anywhere — only `dailyStatusMap` is. On restart:

1. Constructor (lines 104-125) restores `recentStatus` from the persisted `dailyStatusMap` entry
   for today, with its real counts intact.
2. `lastUpdatedStatusCache` is still a brand-new `UserSessionStatusCache()` (static field default),
   so `lastUpdatedStatusCache.getStarttime_of_today() == null`.
3. The *first* scheduler tick's call to `getUserSessionStatusForToday()` (line 196) checks exactly
   that condition to decide "has the day rolled over, reset the cache" — but it's also `true` on
   every restart, not just at midnight. The comment at line 198 (`//reset the cache if the day is
   passed`) doesn't mention the restart case.
4. That branch sets `recentStatus = new UserSessionStatus()` (line 206) — a blank status with all
   counts at 0 — unconditionally overwriting the just-restored `recentStatus` from step 1. The
   matching `dailyStatus` object is only re-inserted into `dailyStatusMap` if no entry for today
   exists yet (line 211 `if (dailyStatusMap.get(todayString) == null)`), so the *persisted* daily
   entry is untouched — but the in-memory `recentStatus` field that `getRecentStatus()`/
   `getRecentStatusMap()` callers actually read from is now zeroed.

Net effect: for the window between process start and the first *successful* backend poll (an
actual response from `report_service`, which repopulates `recentStatus` at line 246), the
dashboard's "today" numbers read as 0 even though the restored, correct numbers are sitting in
`dailyStatusMap`. They self-heal once polling catches up — but catch-up is deliberately bounded to
`MAX_POLL_WINDOW_MS` (30 min, line 64) per tick, so on a busy day recovery isn't instant.

`hourlyStatusMap` (top-level static field in `StatusService`, line 68) has the same "not persisted,
starts empty every restart" property. Separately, `DailyStatus.hourlyStatusTreeMap`
(`domain/DailyStatus.java`) *is* persisted (nested inside `dailyStatusMap`'s JSON) — so there are
two different per-hour maps in play, and only one of them survives a restart. Don't confuse them
when tracing an hourly-stats discrepancy.

The `bootstrap` static boolean (line 54) is the same shape of problem: it's meant to run its
one-time "add to whatever was already counted this hour" branch in `updateHourlyStatus()`
(lines 306-322) once per process, but — like `lastUpdatedStatusCache` — nothing tells it whether
this is a true cold start or a restart mid-hour, so it always takes the bootstrap branch once per
JVM lifetime regardless of which case it actually is.

## Testing implication — confirmed by the test file itself

All the caches above (`dailyStatusMap`, `hourlyStatusMap`, `lastUpdatedStatusCache`,
`lastHourUpdatedStatusCache`, `recentStatus`, `bootstrap`) are **static**, so every
`new StatusService()` call — including each one in `StatusServiceTest.java` — shares the same
state for the lifetime of the test JVM, not just within one instance. `StatusServiceTest` already
documents this explicitly:

```java
// the cache is static and shared with other tests, so compare the two polls rather than
// absolute values
assertEquals(2, second.getTotal_number_of_session_actions_this_day() - first.getTotal_number_of_session_actions_this_day());
```

(`testSessionActionsAccumulateAcrossIncrementalPolls`, `StatusServiceTest.java:111-112`). If you
add a new test that asserts an *absolute* count rather than a delta, it will be order-dependent
and flake depending on what earlier tests in the same run already pushed into the static caches.
Also note each `new StatusService()` in a test starts its own
`Executors.newSingleThreadScheduledExecutor()` with a 1-minute tick (constructor, line 129) — tests
that construct several instances leave that many extra scheduler threads running for the rest of
the test JVM's life.
