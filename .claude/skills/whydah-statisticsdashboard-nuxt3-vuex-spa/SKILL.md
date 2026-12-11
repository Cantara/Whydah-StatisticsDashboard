---
name: whydah-statisticsdashboard-nuxt3-vuex-spa
description: Explains the Nuxt 4 (ssr:false, target:static) + Vuex 4 SPA runtime in Whydah-StatisticsDashboard's `src/main/resources/nuxt-spa` — the reusable `Crud` mixin in `store/basestore.js` wired into `store/api.js`, the `nitro.devProxy` to `/status`/`/env`, why `domain/pages/*.vue` are components not routes, and `nuxt-highcharts`'s global `<highchart>` component. Use when adding a new store action, a new chart, or a new gated API call in this SPA, or debugging why a `$fetch` call works in `npm start` but not after `npm run generate`.
---

# Whydah-StatisticsDashboard Nuxt + Vuex SPA

Frontend lives at `src/main/resources/nuxt-spa`. `package.json` pins `"nuxt": "4.7.1"` —
despite the skill name and the project's own `README.md` ("this app runs on the latest
version of `nuxt 3`"), the installed major is **Nuxt 4**. The README is stale on this
point; trust `package.json`.

## SPA mode, not SSR

`nuxt.config.js`:
```js
ssr: false,
target: 'static',
```
There is no server-rendering and no Nuxt server in production — `npm run generate`
produces static HTML/JS, and the real Java backend (`Main.java`) serves it directly off
the classpath (`StaticContentSupport` registered at `/`, `/_nuxt`, `/nuxt-spa` pointing at
`/nuxt-spa/dist`). That's *why* the store code below can call `$fetch('/status')` with a
bare relative path and no base URL config: in production it's a same-origin request to
the same Java process that served the HTML. `generate.dir` in `nuxt.config.js` is
`dist` only when `APP_ENV=production`; any other `APP_ENV` generates into `dist-<env>`,
a directory the hardcoded `/nuxt-spa/dist` classpath route in `Main.java` never serves —
that mismatch is build-pipeline territory, not this skill, but it's the reason a
non-production generate can look fine locally and 404 everything once deployed.

## The `Crud` mixin pattern (`store/basestore.js` + `store/api.js`)

`store/basestore.js` default-exports a plain ES class (not a Vuex module itself) that
builds `{state, mutations, actions, getters}` for one `endpoint`:

```js
// basestore.js
export default class {
  constructor(endpoint) {
    this.state = { success: null, error: null, storage: {} };
    this.actions = {
      async get({ commit }, { affixPath = "", key = "" }) {
        commit("SET_RESET_STATUS");
        await $fetch(`${endpoint}${affixPath}`).then(data => {
          if (key !== "") commit("SET_DATA", { payload: data, key });
        }).catch(error => commit("SET_ERROR", error));
      },
      // post/put/delete/clearStorage/removeKey are present but commented out
    };
    this.mutations = { SET_DATA, SET_ERROR, SET_SUCCESS, SET_REMOVE_KEY, SET_CLEAR, SET_RESET_STATUS };
  }
}
```

A real Vuex module spreads an instance of it in, then layers its own actions on top:

```js
// store/api.js
import Crud from "@/store/basestore"
const crud = new Crud('')          // endpoint = '' — affixPath carries the whole path
export default {
  namespaced: true,
  name: "api",
  state() { return { ...crud.state } },
  mutations: { ...crud.mutations },
  actions: {
    ...crud.actions,
    async get_usersession_status({ dispatch, state, commit }, { callbackfunc }) {
      await dispatch('get', { affixPath: '/status', key: "get_usersession_status_result" })
      if (state.get_usersession_status_result) {
        callbackfunc?.(state.get_usersession_status_result)
        commit("SET_REMOVE_KEY", "get_usersession_status_result")   // one-shot: result is read then deleted
      }
    },
    async get_environment({ dispatch, state, commit }, { callbackfunc }) { /* same shape, affixPath '/env' */ }
  },
  getters: { ...crud.getters }
}
```

Only `get` is wired up — `basestore.js` has commented-out `post`/`put`/`delete`/
`clearStorage`/`removeKey` blocks (all still written against the old `this.$axios`, not
`$fetch`) and commented-out list-mutation helpers (`SET_LIST_OPS_ADD`, `_UPDATE`,
`_DELETE`, etc.). If you add a write endpoint, you're the first — port the `post`/`put`
shape to `$fetch` yourself rather than assuming it already works, and decide on a key
convention (`get_usersession_status_result` vs the shorter `environment`) when you do:
the existing two call sites don't agree on one.

**The `get_..._result`/`environment` key is a scratch value, not durable state**: the
wrapper action deletes it from the store the instant the `callbackfunc` runs
(`SET_REMOVE_KEY`). Don't read `state.api.environment` reactively from a second
component expecting it to stick around — it's gone after the first consumer's callback
fires. If a second component needs the same data, dispatch again or lift the result up
yourself.

`store/auth.js` is a separate, much simpler namespaced module (`authToken` + `setToken`
mutation) — it does **not** use the `Crud` pattern, it's just a one-field store. It's
populated by `middleware/query-parameters.global.js`, a global route middleware that
reads `from.query.accessToken` on every navigation and commits it to `auth/setToken`.
Nothing currently reads `auth.state.authToken` back out — grep before assuming it's
wired into any outgoing request headers; today it is **not** attached to the `$fetch`
calls in `basestore.js`, it's stored and otherwise unused by this SPA. (The
`accessToken` that the API gate actually checks travels via the Referer header on the
browser's own XHR — see `whydah-statisticsdashboard-accesstoken-auth`.)

## Dev proxy: `/status` and `/env` only

```js
// nuxt.config.js
nitro: {
  devProxy: {
    '/status': { target: 'http://localhost:8088/status', changeOrigin: true },
    '/env':    { target: 'http://localhost:8088/env',    changeOrigin: true },
  }
}
```
This only applies under `npm start` (Nuxt dev server on :3000, proxying to the Java
backend on :8088 per the README). It's a flat 1:1 map — if you add a third backend
route, add a third `devProxy` entry here or `$fetch` from the dev server will try to hit
it on port 3000 and fail; there's no wildcard/catch-all proxy configured.

## `domain/pages/*.vue` are components, not routes

File-based routing only sees `pages/` — today that's just `pages/index.vue`, the
dashboard's single route. `domain/pages/StatsNode.vue`, `domain/pages/StatsRow.vue` and
`domain/pages/Today.vue` are plain components despite the `pages` in their folder name;
they're imported and registered explicitly (e.g. `import StatsNode from
"../domain/pages/StatsNode.vue"` in `pages/index.vue`). Don't expect a URL at
`/domain/pages/...` and don't assume dropping a new file in `domain/pages/` gives it a
route — it won't, only `pages/` does that.

`Today.vue` takes its data as a positional 2-tuple prop, not a plain object:
```js
props: { statsProp: { type: Array, required: true } },
computed: { stats() { return this.statsProp?.[1] } }
```
Its caller builds that tuple from `Object.entries(...).find(...)` (an `[key, value]`
pair) in `pages/index.vue`'s `getToday()` — if you reuse `<Today>` elsewhere, you must
pass the same `[dateKey, DailyStatus]` shape, not the `DailyStatus` object alone.

## Charts: `nuxt-highcharts`, not a hand-rolled plugin

`<highchart :options="...">` (lowercase, no import) is used directly in
`pages/index.vue`, `domain/pages/StatsNode.vue` and `domain/pages/Today.vue`. It's
registered globally by the `nuxt-highcharts` Nuxt module (`modules: [...,
'nuxt-highcharts']` in `nuxt.config.js`) — there is no local plugin wiring it up.

`plugins/highcharts.js.bak` is the pre-migration leftover: a hand-written Vue 2 plugin
that manually imported and registered `highcharts-more`, `networkgraph`, `draggable-points`,
`venn`, `solid-gauge`, `funnel`, `accessibility`, `exporting`, `offline-exporting` and
`export-data` modules, plus custom `packedbubble` drag-event wrapping. None of that is
guaranteed to still be registered under `nuxt-highcharts` — only `line` and `column`
chart types are actually exercised anywhere in the current `.vue` files. If you need one
of those extra modules (gauge, venn, funnel, networkgraph...), check `nuxt-highcharts`'s
own module options for how to opt in; don't resurrect the `.bak` file, and don't assume
parity with what it used to register.

`plugins/filters.js.bak` (Vue 2 global filters: `uppercase`/`capitalize`/`titleize`) and
`plugins/font-awesome.js.bak` (an earlier, simpler FontAwesome plugin) are the same kind
of dead migration leftover — the live equivalent for icons is `plugins/fontawesome.js`,
which `library.add(fas)`s the whole free-solid set and registers `font-awesome-icon`
globally via `defineNuxtPlugin`. All three `.bak` files are reference-only; `.bak` is not
a build extension Nuxt will ever pick up, so they're inert, not a second active plugin.

All three live plugins (`fontawesome.js`, `date-fns.js`, `lodash.js`) follow the same
`defineNuxtPlugin(nuxtApp => nuxtApp.provide('name', obj))` shape, surfacing as
`this.$datefns`, `this.$lodash` in components (e.g. `this.$datefns.parseISO(d)` all over
`pages/index.vue` and `domain/pages/*.vue`). `plugins/lodash.js` only provides `merge`,
`flatten` and `join` — it is not the whole lodash API; add more named imports there
before reaching for `this.$lodash.<anything else>`.

## Store registration

`store/index.js` builds the root store with plain `createStore({ modules: { api,
auth } })` from `vuex@4`, and `plugins/vuex.js` installs it on the app
(`nuxtApp.vueApp.use(store)`) — Nuxt 4 has no built-in Vuex integration (unlike Pinia),
so this wiring is hand-rolled and must be kept if you ever add a third store module.
