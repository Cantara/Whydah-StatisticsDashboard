---
name: whydah-statisticsdashboard-frontend-build-pipeline
description: Explains how the root pom.xml's frontend-maven-plugin drives the Nuxt SPA under src/main/resources/nuxt-spa (Node 22 install, --legacy-peer-deps npm installs, the separate @oxc-parser optional-binding install step, and the "npm run generate" execution) and why Main.java's StaticContentSupport routes hardcode a dist/ directory that only exists after that plugin has run. Use when a `mvn clean install`/`mvn package` build fails during the frontend-maven-plugin executions, when the dashboard 404s on static assets or favicon.ico after a build, when deciding which npm script (start/build/build_local/generate/generate_local) to run for a given APP_ENV, or when touching the frontend-maven-plugin or exec-maven-plugin blocks in pom.xml.
---

# Maven → npm build handoff for the Nuxt SPA

The Java side (Helidon, `no.cantara.tools.stats.Main`) never talks to Node directly at
runtime. It only serves static files that `frontend-maven-plugin` must have already
generated during the Maven build, into
`src/main/resources/nuxt-spa/dist/` (so they end up packaged as a classpath resource
under `/nuxt-spa/dist`). This skill is about that Maven↔npm handoff; it does not cover
the SPA's own Vue/Nuxt runtime structure or the Whydah-wide service landscape — see
`whydah-support-services` / `cantara-whydah` for that.

## The frontend-maven-plugin block (`pom.xml:276-331`)

Four `com.github.eirslett:frontend-maven-plugin` (v2.0.2) executions, in order, all with
`workingDirectory = ${basedir}/src/main/resources/nuxt-spa`:

1. **install-node-and-npm** — pins Node to `v22.14.0` regardless of the host's Node.
2. **install dependencies** — `npm install --legacy-peer-deps`
3. **install oxc binding** — `npm install @oxc-parser/binding-linux-x64-gnu --save-optional --legacy-peer-deps`
4. **npm run build -y** (execution *id* only — the goal it actually runs is `run generate`)

### Why `--legacy-peer-deps` twice, not `--force`

The comments in `pom.xml` at both npm executions spell out the reasoning — don't "clean
this up" to `--force` or drop the flag:

- The ESLint tooling in `package.json` isn't peer-clean: `@nuxtjs/eslint-config@^12` wants
  ESLint 8, `@nuxt/eslint-config@^1` wants 8 or 9, but the project is on ESLint `^10`. A
  plain `npm install` fails with `ERESOLVE`.
- No `package-lock.json` is committed (check `.gitignore` / `git ls-files` — there isn't
  one), so `mvn release:perform` resolves the whole tree from scratch on every release.
  `--force` on npm 10 against that from-scratch resolution crashes with `Cannot read
  properties of null (reading 'edgesOut')` — that's the specific failure `--legacy-peer-deps`
  avoids.

### The oxc binding step is a separate, repeated install on purpose

`package.json` already lists `@oxc-parser/binding-linux-x64-gnu` under
`optionalDependencies`. The Maven build still runs a *second*, explicit
`npm install @oxc-parser/binding-linux-x64-gnu --save-optional --legacy-peer-deps` step
(execution id `install oxc binding`) after the main `npm install`. If you're tempted to
delete this execution as redundant with the `optionalDependencies` entry, don't — npm's
optional-dependency resolution for this native binding isn't reliable enough on its own
in this pipeline, which is presumably why the build pins it down explicitly a second time.
If you ever need a different target platform's binding (e.g. CI on a non-glibc or
non-x64 runner), this is the line to change, and you'd need the matching
`@oxc-parser/binding-*` package name for that platform.

### `npm run build -y`'s id is misleading

Despite the execution `<id>npm run build -y</id>`, its `<configuration><arguments>` is
`run generate`, not `run build`. It invokes the `generate` script in `package.json`:
`cross-env APP_ENV=production nuxt generate`. `APP_ENV=production` is baked into that
npm script itself (not inherited from the Maven process's environment), so the Maven
build always generates the production variant regardless of what env vars `mvn` was
invoked with.

## `APP_ENV` fans out into different output directories — only one matches Main.java

`nuxt.config.js`:

```js
generate: {
  dir: process.env.APP_ENV === 'production' ? 'dist' : `dist-${process.env.APP_ENV}`
}
```

And `package.json` scripts:

| script | APP_ENV | mode | output |
|---|---|---|---|
| `generate` | production | `nuxt generate` | `dist/` |
| `generate_local` | local | `nuxt generate` | `dist-local/` |
| `build` | production | `nuxt build` | `.output/` (Nitro build, not a static `generate`) |
| `build_local` / `build_qa` / `build_devtest` | local/qa/devtest | `nuxt build` | `.output/` |
| `start` | local | `nuxt dev` | nothing on disk — dev server only |

Only `npm run generate` (the one the Maven build actually runs) writes to the literal
`dist/` path. If you manually run `generate_local` while debugging and then try to run
the Java app against it, you'll get 404s, because `Main.java` statically hardcodes
`/nuxt-spa/dist`, `/nuxt-spa/dist/_nuxt`, and the favicon path (see below) — it has no
`APP_ENV` concept and does not know about `dist-local`.

`dist/`, `dist-*/`, and `.output/` are all covered by
`src/main/resources/nuxt-spa/.gitignore` ("Nuxt generate" → `dist`, plus `.next`/`.nuxt`/
`.output` entries) — none of these are committed. A fresh checkout genuinely has no
`dist/` until `frontend-maven-plugin` (or you, manually) runs `npm run generate` inside
`src/main/resources/nuxt-spa`.

## `Main.java`'s static routes assume `dist/` already exists

`startServer()` (`src/main/java/no/cantara/tools/stats/Main.java:78-100`) registers:

```java
.register(contextPath + "/nuxt-spa", StaticContentSupport.builder("/nuxt-spa").build())
.register(contextPath + "/_nuxt", StaticContentSupport.builder("/nuxt-spa/dist/_nuxt").build())
.register(contextPath + "/", StaticContentSupport.builder("/nuxt-spa/dist")
        .welcomeFileName("index.html").build())
```

These are classpath-resource paths, resolved against whatever `src/main/resources/`
contains at *compile/package* time — if you run `mvn exec:java` (or launch `Main` from
an IDE) without having let `frontend-maven-plugin` populate `dist/` first, these routes
serve nothing (no `index.html`, no `_nuxt` assets) even though the Java code compiles
and starts fine. There's no fallback or generation-on-demand; the dependency is purely
"Maven ran the npm executions before this classpath was built."

### The favicon route double-prefixes the path (`Main.java:79-93`)

```java
String favicon = "/nuxt-spa/dist/%s".formatted(environmentConfig.getEnvironmentFavicon());
...
.register(contextPath + "/favicon.ico", StaticContentSupport.builder("/nuxt-spa/dist/%s".formatted(favicon))
        .build())
```

`favicon` is already the full path (e.g. `/nuxt-spa/dist/quadim.favicon.ico`, from
`environment_config.json`'s `"favicon"` key via `EnvironmentConfig.getEnvironmentFavicon()`).
The second `.formatted(favicon)` re-wraps it with the same `/nuxt-spa/dist/%s` prefix,
producing `/nuxt-spa/dist//nuxt-spa/dist/quadim.favicon.ico` as the actual
`StaticContentSupport` resource root. If `favicon.ico` ever turns out to 404 in a running
instance, start here rather than assuming the asset is simply missing from `dist/` —
the resource path being built is wrong independently of whether the file was generated.

## Local frontend dev doesn't go through any of this

`npm run start` (`cross-env APP_ENV=local nuxt dev`) runs Nuxt's own dev server and never
touches `dist/`. Its `nitro.devProxy` config (`nuxt.config.js`) proxies `/status` and
`/env` to `http://localhost:8088`, matching `server.port=8088` in
`src/main/resources/application.properties` — i.e. the expected local workflow is the
Java backend running separately on 8088 (e.g. `mvn exec:java`) while `nuxt dev` serves
the SPA on its own port and proxies the two API paths through. This dev path is
independent of the `frontend-maven-plugin`/`dist/` story above; don't conflate a `nuxt
dev` 404 on `/status` (a proxy/backend-not-running problem) with a `dist/`-not-generated
problem on the packaged Java app.
