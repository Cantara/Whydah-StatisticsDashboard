---
name: whydah-statisticsdashboard-accesstoken-auth
description: Explains the bespoke `accessToken` gate on /status and /env (and their /api/ aliases) in Whydah-StatisticsDashboard — the query-param-vs-Referer-header fallback, the case-sensitivity asymmetry between them, the case-insensitive token compare, and the 404-vs-401 inconsistency between the two endpoints. Use when reading or changing `StatusResource.java`, debugging an unexpected 404/401 "unauthorized" from this dashboard, wiring up a new gated endpoint, or reviewing whether this check is actually secure.
---

# StatisticsDashboard accessToken Gate

This is a dashboard-local, hand-rolled shared-secret check — **not** Whydah's real
SSO/token-service auth (that's `whydah-sts-development`). It only protects two routes
in this one repo. Lives entirely in:

- `src/main/java/no/cantara/tools/stats/status/StatusResource.java`
- `src/main/java/no/cantara/tools/stats/Main.java` (wires the token in)
- config key `server.accessToken` (`src/main/resources/application.properties`)

## How the gate works

`Main.main()` reads `server.accessToken` and passes it into `new StatusResource(accessToken)`.
Both `showUserSessionStatus` (`/status`, `/api/status`) and `showEnvironment` (`/env`, `/api/env`)
repeat the same pattern inline (not shared via a helper method — if you fix one, check the other):

```java
if (accessToken != null && accessToken.length() > 0) {
    String AccessTokenParam = request.queryParams().first(ACCESS_TOKEN_PARAM_NAME) // "accessToken", exact case
            .orElseGet(() -> {
                Optional<URI> referer = request.headers().referer();
                return referer.isPresent() ? getAccessTokenInReferer(referer.get()) : null;
            });
    if (!accessToken.equalsIgnoreCase(AccessTokenParam)) { ... reject ... }
}
```

**The gate is a no-op if `server.accessToken` is unset/empty.** The integration test
(`StatusResourceIntegrationTest`) relies on exactly this — it builds `new Main("")`, so none
of the gate logic in this skill is exercised by that test. There is no test anywhere in the
repo that exercises the token-rejection path; if you touch the gate, you're flying blind on
regressions unless you add one.

## The query-param vs. Referer fallback is asymmetric

Lookup order, per request:
1. `request.queryParams().first("accessToken")` — the request's **own** query string,
   exact case `accessToken`.
2. Only if that's absent, fall back to `getAccessTokenInReferer(refererUri)`, which parses
   the **Referer header's** query string and checks `accesstoken` (all-lowercase) first,
   then `accessToken`.

So case-insensitivity only exists on the Referer-header path, not on the direct query
param. A direct request to `/status?accesstoken=AccessToken` (lowercase param name, no
Referer header) finds nothing in step 1 (case-sensitive miss) and has nothing to fall back
to in step 2 → rejected, even though the token *value* would have matched. This only works
in practice because the Nuxt SPA always links with the camelCase param and the browser then
sends that URL as `Referer` on the XHR calls to `/api/status` / `/api/env` — i.e. the fallback
path is actually the primary path for in-app calls, and the "direct query param" path is more
of a curl/manual-testing convenience.

The token *value* comparison itself (`equalsIgnoreCase`) is case-insensitive either way.

## /status and /env disagree on failure response

- `showUserSessionStatus` (`/status`): rejects with **404** and body `{"reason":"unauthorized"}`.
- `showEnvironment` (`/env`): rejects with **401** and body = `environmentConfig.getDefaultEnvironment()`
  (a real `Environment` object: `{"environmentName":"Statistics Dashboard","environmentFavicon":"quadim.favicon.ico"}`),
  not an error payload.

If you're adding a new gated endpoint or writing a client against these, don't assume one
status code or one error shape covers both. `/env`'s current leak is low-value info (just the
default display name/favicon, not real env data), but it's a leak-on-auth-failure pattern worth
not copying forward if you add a third gated endpoint.

Both methods wrap the `equalsIgnoreCase` call in a `try/catch` "just in case" — but `accessToken`
is already null-checked by the outer `if`, and `String.equalsIgnoreCase(null)` returns `false`
rather than throwing, so that catch block is dead code, not a real safety net. Don't read it as
evidence the comparison can throw.

## Operational gotchas, not just code

- **Default token is a literal, checked-in value**: `application.properties` ships
  `server.accessToken=AccessToken`. Any deployment that doesn't override this (e.g. via
  `local_override.properties` or env-specific config) is gated by the literal string
  `"AccessToken"` — effectively ungated against anyone who's read this file.
- **The token is printed to stdout on startup**, in `Main.startServer()`:
  `System.out.println(" Visit Dashboard at: " + endpoint + "/?accessToken=" + accessToken);`
  (and again for the `/status/` line). If startup logs are captured anywhere (CI logs,
  log aggregation), the token is in them in plaintext.
- **Not gated at all**: `/health` (`HealthResource`), all static content
  (`/nuxt-spa`, `/_nuxt`, `/favicon.ico`, `/`), and the `OPTIONS` handlers for every route
  (`showUserSessionStatusOptionHeaders` always returns 200 — CORS preflight isn't covered
  by the token check, which is normal for `OPTIONS` but worth knowing isn't an oversight to "fix").

## When extending this

If you add a new endpoint that should share this gate, don't invent a third variant — pull the
query-param/Referer-fallback/`equalsIgnoreCase` block out into a shared method on `StatusResource`
first (it's currently duplicated twice), and pick one status code/error-shape convention rather
than adding a third inconsistent pair.
