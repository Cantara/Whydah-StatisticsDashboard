---
name: whydah-statisticsdashboard-environment-branding
description: Explains how `environment_config.json` (environment_name + favicon) white-labels a Whydah-StatisticsDashboard deployment across THREE independent consumers — the Nuxt build-time `<link rel=icon>`, the Java backend's static `/favicon.ico` route, and the runtime `/env` API used by the in-page logo — and where each one breaks. Use when rebranding a deployment for a new tenant, debugging a wrong/missing favicon or dashboard title, or touching `EnvironmentConfig.java`, `ConfEnv.java`, `nuxt.config.js`, or `Main.java`'s static routes.
---

# Environment branding: environment_config.json fan-out

One JSON file, `environment_config.json` at the repo root, drives white-labeling. It
has exactly two fields (`ConfEnv.java`):

```json
{
  "environment_name": "Statistics Dashboard",
  "favicon": "quadim.favicon.ico"
}
```

It is read independently by **three different places**, at **two different times**
(JVM startup vs. frontend build time), and none of them talk to each other. Changing
the file does not uniformly update "the favicon" — it updates up to three different
things, on different schedules.

## The three consumers

1. **Nuxt build-time `<link rel="icon">`** — `src/main/resources/nuxt-spa/nuxt.config.js:1,20`
   ```js
   const config = require("../../../../environment_config.json"); // 4 dirs up = repo root
   ...
   link: [{ rel: 'icon', type: 'image/x-icon', href: `/${config.favicon}` }]
   ```
   This runs once, at `npm run generate` time (invoked by `frontend-maven-plugin` during
   `mvn package`, see `pom.xml`'s `npm run build -y` execution). The resulting `<link>`
   tag is baked into the static `dist/index.html`. **This is the actual browser-tab
   favicon.** Restarting the jar after editing `environment_config.json` does **not**
   change it — only a rebuild (`mvn package`, or `npm run generate` with
   `APP_ENV=production`) regenerates `dist/index.html`.

2. **Backend static `/favicon.ico` route** — `Main.java:78-93`. `EnvironmentConfig`
   is constructed once in `Main`'s constructor and read via plain
   `new FileInputStream("./environment_config.json")` (`EnvironmentConfig.java:86`) —
   **relative to the process's working directory**, not the classpath, not the repo
   root. This only takes effect on JVM startup; editing the JSON while the jar is
   running has no effect until restart.

   **Known bug, worth checking before you rely on this route**: the resource path is
   built twice.
   ```java
   // Main.java:79
   String favicon = "/nuxt-spa/dist/%s".formatted(environmentConfig.getEnvironmentFavicon());
   // Main.java:92
   .register(contextPath + "/favicon.ico", StaticContentSupport.builder("/nuxt-spa/dist/%s".formatted(favicon))
   ```
   `favicon` is already the full path (`/nuxt-spa/dist/quadim.favicon.ico`), then it's
   substituted into `"/nuxt-spa/dist/%s"` again, producing
   `/nuxt-spa/dist//nuxt-spa/dist/quadim.favicon.ico` as the static-content base. In
   practice the browser never hits this route anyway, because consumer #1's baked-in
   `<link>` already points straight at the public asset — but if you're debugging why
   a dedicated `GET /favicon.ico` 404s, this is why, not the config file.

3. **Runtime `/env` (and `/api/env`) API** — `StatusResource.java:60-61,113-138`, its
   **own separate** `EnvironmentConfig` instance (`StatusResource.java:41`, independent
   of Main's). Returns the `Environment` domain object as JSON. Consumed by the Vuex
   action `api/get_environment`, dispatched in `pages/index.vue:172` on `mounted()`,
   bound to the **in-page logo**: `<img :src="env.favicon">` (`index.vue:11,21`) — the
   small icon next to the title inside the dashboard, not the browser tab icon.
   - This `<img>` uses a **bare relative filename** (no leading `/`), so it resolves
     relative to the current page URL and happens to work under a non-empty
     `server.context-path`.
   - Consumer #1's baked-in favicon `href` is **absolute** (`/${config.favicon}`), so
     under a non-default `server.context-path` (see `Main.getConfiguredContextPath()`)
     the tab favicon will point at the server root and 404 while the in-page logo
     still renders fine. If someone reports "the logo on the page is right but the
     browser tab icon is wrong/missing" under a custom context path, this is the
     mechanism.
   - `Environment.getName()` **uppercases** the name (`Environment.java:30-33`:
     `return name.toUpperCase();`). Whatever casing you put in `environment_name`,
     the `/env` payload and the on-page title are always shouty-cased. This is easy
     to mistake for a frontend CSS `text-transform` — it isn't, it's server-side.

## Rebranding checklist (what the README leaves out)

`README.md` only says "modify `./environment_config.json`... favicon should match the
target." In practice, for a new tenant you need all of:

1. Drop the actual icon file into `src/main/resources/nuxt-spa/public/<name>.favicon.ico`
   — Nuxt's `public/` dir is copied verbatim to the generate output root. Two tenants'
   icons already live there: `quadim.favicon.ico` and `1881.favicon.ico`.
2. Point `environment_config.json`'s `favicon` at that filename (just the filename,
   no path).
3. **Rebuild** (`mvn package`, which runs `npm run generate`) — editing the JSON alone
   and restarting the jar only changes the `/env` API payload and the in-page `<img>`,
   never the browser tab icon.
4. Run the jar with its working directory at the location containing
   `environment_config.json` — `EnvironmentConfig`'s `FileInputStream("./environment_config.json")`
   is CWD-relative. If the file isn't found, `exists` stays `false`, `environmentName`/
   `environmentFavicon` stay empty strings (the field initializers), and — note —
   `getDefaultEnvironment()` (`"Statistics Dashboard"` / `"quadim.favicon.ico"`) is
   **never called automatically** to fill that gap; it's only used explicitly in
   `StatusResource`'s `/env` handler as the 401/fallback response, not inside
   `EnvironmentConfig` itself.

## Local-dev trap: generate output directory

`nuxt.config.js:55-56`:
```js
generate: { dir: process.env.APP_ENV === 'production' ? 'dist' : `dist-${process.env.APP_ENV}` }
```
`Main.java`'s static routes are hardcoded to `/nuxt-spa/dist`. The Maven build is safe
because `package.json`'s `"generate"` script hardcodes `cross-env APP_ENV=production`.
But if you run `npm run generate_local` (or any non-`generate` script) expecting the
Java server to pick it up, the output lands in `dist-local` and the backend's static
routes find nothing there.
