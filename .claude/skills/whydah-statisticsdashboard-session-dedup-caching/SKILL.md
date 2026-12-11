---
name: whydah-statisticsdashboard-session-dedup-caching
description: Explains the UserSessionStatusCache / lastUpdatedStatusCache dedup-by-synthetic-key pattern (function+userid string concatenation, not a real composite key) and the ssolwaadmin/useradmin exclusion filter in StatusService, including where that filter is silently NOT applied. Use when touching activity counting/dedup logic in StatusService.java, debugging why login/registration/deletion counts look wrong or double-counted, or adding a new per-appId or per-hour breakdown of UserSessionActivity data.
---

# StatusService session dedup caching

`StatusService` (`src/main/java/no/cantara/tools/stats/status/StatusService.java`) counts
unique logins/registrations/deletions for "today" by polling `report_service` for
`UserSessionActivity` records and folding them into a `UserSessionStatusCache`
(`src/main/java/no/cantara/tools/stats/domain/UserSessionStatusCache.java`). The cache is not a
database — it's an in-memory `Set<String>` dedup table keyed on a **synthetic string key**, and
that key construction is the whole mechanism. Get it wrong and counts silently inflate or
collapse across unrelated users.

## The synthetic key

Every dedup `Set` in `UserSessionStatusCache` (`logins`, `registered_users`, `deleted_users`, and
the `*_by_appId` maps) is keyed by **plain string concatenation** of function + userid, built
inline at each call site, e.g. (`StatusService.java:492`):

```java
logins.add(activity.getData().getUsersessionfunction() + "" + activity.getData().getUserid());
```

There is no delimiter. `"userSessionAccess" + "" + "petter"` → `"userSessionAccesspetter"`. This
is **not** a hash, not a `Set<Pair>`, not a record — it's a single concatenated `String` used as
a `HashSet` member. Two important consequences:

- **Collision risk is real, not theoretical.** Because there's no separator, a userid that
  happens to start where another function name's suffix would land can theoretically collide
  (e.g. different `(function, userid)` pairs producing the same concatenation). In practice this
  hasn't bitten because `usersessionfunction` values are a fixed, known small set
  (`userSessionAccess`, `userCreated`, `userDeleted`, `userSessionVerification` — these are
  only enumerated as string literals in `StatusService.java`'s `if`/`else if` chains (e.g.
  lines 412-422, 491-499); `UserSessionActivityData.java` itself just declares
  `usersessionfunction` as a plain `String` field with no enum/fixed-value list), but any new
  function value should be checked against this before being added.
- **The key format is duplicated four times** with no shared helper: once in
  `getUserSessionStatusDataFromActivityStatistics` (the top-level dedup) and three more times
  inside `getUserApplicationStatisticsDataFromActivityStatistics` (per-appId, and again per-appId
  inside the per-hour block). If you change the key format, you must change it in all four places
  or the dedup sets will silently stop deduplicating against each other (they're separate `Set`
  instances per appId/hour anyway, but a format mismatch would still break any future code that
  compares keys across these caches).

## Two parallel cache tiers, same key shape

- `lastUpdatedStatusCache` (static field, `StatusService.java:61`) — the whole-day cache, reset
  when `starttime_of_today` rolls past midnight.
- `lastHourUpdatedStatusCache` (`TreeMap<String, UserSessionStatusCache>`, keyed by
  `"yyyy-MM-dd:HH"` strings from `simpleHourFormatter`) — one `UserSessionStatusCache` per hour
  bucket, built up in `getUserApplicationStatisticsDataFromActivityStatistics`.

Both tiers use the identical synthetic-key dedup pattern independently — the per-hour cache is
not derived from the daily one, it's populated by re-running the same activity stream through a
second copy of the same `if/else` dedup logic (`StatusService.java:429-450`). If you fix a bug in
one tier's key construction, check whether the parallel block in the other tier needs the same
fix.

## The ssolwaadmin/useradmin exclusion — and where it's missing

The **top-level** dedup in `getUserSessionStatusDataFromActivityStatistics`
(`StatusService.java:482-485`) filters out two service/admin accounts before counting anything:

```java
activities.getUserSessions().stream().filter(i -> i.getData().getApplicationid() != null
        && !i.getData().getUserid().equalsIgnoreCase("ssolwaadmin")
        && !i.getData().getUserid().equalsIgnoreCase("useradmin")
).forEach(activity -> { ... });
```

This keeps the health-check/admin accounts' own login noise out of
`number_of_unique_logins_this_day` etc.

**The per-appId breakdown does not have this filter.** `getUserApplicationStatisticsDataFromActivityStatistics`
(`StatusService.java:405`) filters only on `i.getData().getApplicationid() != null` — `ssolwaadmin`
and `useradmin` activity *is* counted into `*_by_appId` sets (and therefore into
`getAllRegisteredLogins()`/`getAllRegisteredUsers()`/`getAllRegisteredDeletions()` on
`UserSessionStatusCache`, which sum the first `*_by_appId` bucket plus the top-level set). This is
either an intentional difference (per-app stats legitimately want to see admin activity) or a gap
— but it means **the top-level daily total and the sum of per-appId totals can diverge** by
however much `ssolwaadmin`/`useradmin` activity occurred. Don't assume the two numbers should
reconcile without checking this filter asymmetry first; this is the first thing to check if a
"total" and a "per-app sum" ever look inconsistent.

If you add a new exclusion (another service account, say), apply it in both places or document
explicitly that it's top-level-only.
