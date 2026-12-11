---
name: whydah-statisticsdashboard-upstream-integration-contract
description: Documents the exact field-name contract StatusService depends on for the UIB and STS health endpoints — getTotalOfUsers/getTotalOfSessions/getTotalOfApplications/getTotalOfThreats in StatusService.java, which string-parse 'users (DB)', 'AuthenticatedUserTokenMapSize', 'ConfiguredApplications' and 'ThreatSignalRingbufferSize' out of raw JSON health responses, plus the uncaught-exception risk when a field is missing and the dead getTotalOfThreats() path. Use when touching these four methods, debugging why total-users/sessions/applications show 0 on the dashboard, changing UIB/STS health endpoint output, or wiring a new field from those health checks into the app.
---

# StatusService's UIB/STS health-endpoint contract

`StatusService` (`src/main/java/no/cantara/tools/stats/status/StatusService.java`, lines 332-390)
depends on two *other* Whydah services' `/health`-style JSON responses for counts it has no other
way to get: total registered users, active sessions, configured applications. This is separate
from — and easy to confuse with — this app's own `/health` (`HealthResource.java`), and also
separate from the `report_service` polling contract (the `/observe/statistics/all/usersession`
camelCase `startTime`/`endTime` params and their silent-fallback-to-24h failure mode are already
covered by the sibling skill `whydah-statisticsdashboard-polling-and-rollup` — not repeated here).

## The three config endpoints and four field reads

Three base URLs, from `ApplicationProperties` (constructor, lines 77-96; the dev values below
are the defaults baked into `src/main/resources/application.properties`, and
`src/test/resources/test_override.properties` repeats the same three URLs for tests —
`local_override.properties` at the repo root does **not** set any of these three, only
`app.stats.keep-history-in-days`/`app.stats.appids`/`app.stats.timezone`):

| Property | Dev value | Used by |
|---|---|---|
| `app.reportservice` | `https://whydahdev.cantara.no/reporter` | `report_service` (polling, not this skill) |
| `app.uib-health` | `https://whydahdev.cantara.no/uib/health` | `getTotalOfUsers()` |
| `app.sts-health` | `https://whydahdev.cantara.no/tokenservice/health` | `getTotalOfSessions()`, `getTotalOfApplications()`, `getTotalOfThreats()` |

Each getter does a bare `Unirest.get(...).asJson().getBody().getObject().getString("<field>")`
and parses the result as an `Integer`:

| Method | Endpoint | Exact JSON field read |
|---|---|---|
| `getTotalOfUsers()` (line 332) | `uib_health_service` | `"users (DB)"` — literal space + parens |
| `getTotalOfSessions()` (line 347) | `sts_health_service` | `"AuthenticatedUserTokenMapSize"` |
| `getTotalOfApplications()` (line 362) | `sts_health_service` | `"ConfiguredApplications"` |
| `getTotalOfThreats()` (line 377) | `sts_health_service` | `"ThreatSignalRingbufferSize"` |

These field names are the real contract. There's no DTO, no shared constant, no schema — just a
hardcoded string literal per method. If UIB or STS ever renames one of these keys (or nests it
under a sub-object), the dashboard silently shows `0` for that metric (see failure mode below),
with no compile-time or obvious runtime signal.

## Three separate HTTP GETs to the same STS endpoint, every poll

`getTotalOfSessions`, `getTotalOfApplications`, and `getTotalOfThreats` each issue their *own*
`Unirest.get(sts_health_service)` call. All three are called (well, two of the three — see below)
from `getUserSessionStatusForToday()`, which runs on the 1-minute scheduler
(`StatusService.java:130-154`). That's up to 3x redundant GETs to the exact same URL per poll
tick instead of one fetch + three field reads off the same `JsonNode`. If you're touching this
code for a performance or rate-limiting reason, collapsing these three calls into one is the
obvious win, not a change to the dedup/rollup logic covered elsewhere.

## `getTotalOfThreats()` is dead code

Only `getTotalOfUsers()`, `getTotalOfSessions()`, and `getTotalOfApplications()` are actually
called, from `getUserSessionStatusForToday()` (lines 243-245):

```java
status.setTotal_number_of_users(getTotalOfUsers());
status.setNumber_of_active_user_sessions(getTotalOfSessions());
status.setTotal_number_of_applications(getTotalOfApplications());
```

`getTotalOfThreats()` has no caller anywhere in `src/main` or `src/test` (confirmed by grepping
the whole tree). `ThreatSignalRingbufferSize` is parsed and then thrown away — the method exists
but nothing on `UserSessionStatus` is ever set from it. Before wiring a "threats" tile into the
UI, check whether this was abandoned deliberately or just never finished; don't assume the field
is already flowing anywhere.

## Failure mode: a missing field is NOT caught the way you'd expect

Every one of these four methods wraps its call in `catch (UnirestException e)` only:

```java
try {
    String count_from_uib = Unirest.get(uib_health_service)
            .asJson().getBody().getObject().getString("users (DB)");
    return Integer.valueOf(count_from_uib != null ? count_from_uib : "0");
} catch (UnirestException e) {
    logger.error("Exception: ", e);
}
return 0;
```

`UnirestException` only covers network/HTTP-transport failures. The `getString(...)` call on the
response body's JSON object, if the key is absent (or present under a different name/casing/
nesting), throws a `JSONException` from the JSON object implementation — a different exception
type that this `catch` does not match. (This is the standard `org.json`-compatible `getString`
contract that Unirest's bundled JSON wrapper follows; not independently executed against a live
response here, so treat it as a strong inference rather than an observed stack trace.) That
means: on a field rename, the method does **not** return `0` through its own `catch` block and
log a clean per-field error the way a transport failure would. The `JSONException` instead
propagates up out of `getTotalOfUsers()`/`getTotalOfSessions()`/`getTotalOfApplications()` into
`getUserSessionStatusForToday()`'s outer `catch (Exception ex)` (line 283), which logs
`"getUserSessionStatusForToday Exception"` and returns the *previous* `status` object — so the
**whole poll tick's new session/login/registration numbers are also discarded**, not just the one
broken health-endpoint count. A broken UIB/STS field doesn't just zero out one tile; it can stall
the whole dashboard's "today" numbers at their last-good value, with a single generic exception
log line that doesn't name which of the three fields was the actual cause.

## Test coverage is effectively one live network call, not a contract test

`StatusServiceTest.testParseResponseToUserSessionStatus` calls `s.getTotalOfUsers()` directly
(line 86) and asserts `status.getTotal_number_of_users() > 0` — but nothing stubs
`uib_health_service`, so this test makes a real HTTP call to
`https://whydahdev.cantara.no/uib/health` (from `test_override.properties`) every run. It is the
*only* test touching any of these four methods: `getTotalOfSessions`, `getTotalOfApplications`,
and `getTotalOfThreats` have zero test coverage, and none of the four have a test that pins the
exact field-name string being read. Changing a field name here can only be caught by this one
flaky, network-dependent assertion going from `>0` to `0` on dev — not by anything that checks
*which* field broke.
