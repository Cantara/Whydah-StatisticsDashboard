---
name: whydah-statisticsdashboard-helidon-routing-statics
description: Explains Main.java's Helidon 2.x SE WebServer wiring — the CORS builder, the registration-order dependency between the REST services and the four StaticContentSupport mounts (favicon, /nuxt-spa, /_nuxt, / welcome file), contextPath handling, and how GlobalExceptionHandler turns a Helidon NotFoundException into a 301 redirect to "/" for SPA client-side routes — plus a verified favicon path bug. Use when adding/reordering a route or static mount in Main.startServer, debugging a 404 or wrong-content response from a static asset, changing server.context-path, or touching GlobalExceptionHandler's error-type dispatch.
---

# Main.java Helidon routing & static-content wiring

`Main.startServer(int port, String contextPath)`
(`src/main/java/no/cantara/tools/stats/Main.java:78-136`) builds one `Routing` for Helidon 2.x
SE (`helidon.version` 2.6.14 in `pom.xml`) and it is entirely order-sensitive: `Routing.builder()`
matches registrations in the order they were added, so anything registered *after* a mount that
can claim the same path never runs for requests that mount handles.

## Registration order (as written, lines 88-102)

1. `corsSupport` (applies to everything)
2. `healthResource` at `contextPath`
3. `statusResource` at `contextPath`
4. `StaticContentSupport` for `contextPath + "/favicon.ico"`
5. `StaticContentSupport` for `contextPath + "/nuxt-spa"` → classpath `/nuxt-spa` (the **whole**
   `src/main/resources/nuxt-spa` tree — source `.vue`/`.js`/`README.md` files included, not just
   the build output)
6. `StaticContentSupport` for `contextPath + "/_nuxt"` → classpath `/nuxt-spa/dist/_nuxt`
7. `StaticContentSupport` for `contextPath + "/"` → classpath `/nuxt-spa/dist`, with
   `.welcomeFileName("index.html")`
8. `.error(Throwable.class, GlobalExceptionHandler.handleErrors(...))`

**Why the order matters:** step 7 mounts a `StaticContentSupport` at the *root* of `contextPath`.
If it were registered before steps 2-6, every request — `/health`, `/status/`, `/_nuxt/x.js`,
`/favicon.ico` — would be offered to the dist-root static handler first. Since none of those
paths exist as literal files under `nuxt-spa/dist` (except by accident), Helidon would raise a
`NotFoundException` for most of them before `healthResource`/`statusResource` ever got a chance
to run, and the 404 would get caught by `GlobalExceptionHandler` and turned into a 301 to `/`
(see below) instead of a real health/status response. **New routes and static mounts must be
added before the final `"/"` registration, not after.**

`/_nuxt` exists as its own mount (distinct from `/nuxt-spa`) because Nuxt's default
build-assets directory is `_nuxt` and the generated HTML references asset URLs rooted at
`/_nuxt/...`, not `/nuxt-spa/dist/_nuxt/...`. The `/nuxt-spa` mount's classpath root and the
browser-facing `/_nuxt` URL prefix are two different namespaces that happen to both point inside
`nuxt-spa/dist/_nuxt` on disk — don't assume collapsing them to one mount is safe.

## Known bug: the favicon mount double-prefixes its path

```java
// Main.java:79
String favicon = "/nuxt-spa/dist/%s".formatted(environmentConfig.getEnvironmentFavicon());
...
// Main.java:92
.register(contextPath + "/favicon.ico", StaticContentSupport.builder("/nuxt-spa/dist/%s".formatted(favicon))
        .build())
```

`favicon` is already the full classpath path (e.g. `/nuxt-spa/dist/quadim.favicon.ico`,
`environmentConfig.getEnvironmentFavicon()` comes from `EnvironmentConfig.getEnvironmentFavicon()`
/ `environment_config.json`'s `favicon` field, default `"quadim.favicon.ico"` via
`EnvironmentConfig.getDefaultEnvironment()`). Line 92 then runs it through the
`"/nuxt-spa/dist/%s"` template **again**, producing
`/nuxt-spa/dist//nuxt-spa/dist/quadim.favicon.ico` — a path that doesn't exist on the classpath.
Confirmed by reading the code; not confirmed at runtime in this pass. If favicon requests are
404-ing (and therefore getting redirected to `/` per the fallback below), this double-format is
the first place to look. The fix is to pass `environmentConfig.getEnvironmentFavicon()` directly
(or the already-built `favicon` variable) to `StaticContentSupport.builder(...)` without
re-applying the `"/nuxt-spa/dist/%s"` template.

## CORS: two stacked `CrossOriginConfig` entries

```java
CorsSupport corsSupport = CorsSupport.builder()
        .addCrossOrigin(CrossOriginConfig.builder()
                    .allowOrigins("http://localhost:3000", "http://localhost:8088")
                    .allowMethods("*")
                    .build())
        .addCrossOrigin(CrossOriginConfig.create())
        .build();
```

The first entry is scoped to the two local dev origins (Nuxt dev server on `:3000`, the
packaged app's own port `:8088` from `application.properties`) and allows all methods. The
second, `CrossOriginConfig.create()`, is Helidon's default config added as a catch-all after it.
If dev CORS behavior changes unexpectedly, check which of the two entries Helidon is matching
first — both are registered on the same `CorsSupport`, order between them can matter the same
way route order does.

## contextPath handling

`Main.getConfiguredContextPath()` reads `server.context-path` (empty string by default, see
`application.properties:6`) and strips exactly one trailing `/` if present:

```java
String contextPath = serverContextPath.endsWith("/") ? serverContextPath.substring(0, serverContextPath.length() - 1) : serverContextPath;
```

Every route/mount in `startServer` is then built as string concatenation —
`contextPath + "/nuxt-spa"`, `contextPath + "/favicon.ico"`, etc. There's no leading-slash
normalization: a configured context path must already start with `/` (e.g. `/stats`), or the
concatenated paths will be malformed (`stats/nuxt-spa` instead of `/stats/nuxt-spa`).

## SPA fallback is a 301 redirect, not an index.html serve

`GlobalExceptionHandler.handleErrors(String errorlevel)`
(`src/main/java/no/cantara/tools/stats/exception/GlobalExceptionHandler.java:9-29`) is the one
`Throwable.class` error handler for the whole routing. It walks the cause chain looking for an
`AppException`:

```java
Throwable root = t;
while (!(root instanceof AppException) && root.getCause() != null) {
    root = root.getCause();
}
```

If it finds one, it serializes it via `ExceptionConfig.handleSecurity(...)` (business-logic
error shaping — see the other Whydah-StatisticsDashboard skills for that). Otherwise:

- `root instanceof NotFoundException` (the type Helidon's `StaticContentSupport` throws when a
  requested path has no matching file) → `res.status(301).header(Location, "/"); res.send()`.
  This is **not** the common SPA pattern of serving `index.html` for every unmatched path — it's
  a hard redirect back to the context root, which the browser then re-requests and *that* request
  is what actually hits the `"/"` welcome-file mount and gets `index.html`.
- Anything else → `req.next(t)`, passed through to Helidon's own default error handling.

Consequence worth knowing: because this is a redirect to the bare root rather than an in-place
index.html serve, any query string on the original request (notably `?accessToken=...` — see
`nuxt-spa/middleware/query-parameters.global.js`, which reads `accessToken` from `from.query` to
set the auth token) is dropped. This app effectively has a single real page
(`nuxt-spa/pages/index.vue`), so the fallback mostly exists to turn stray/typo'd/crawler paths
into a clean redirect rather than a 404 — it is not a general deep-link-preserving SPA fallback.
