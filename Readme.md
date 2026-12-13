# bini-overlay

**Development overlay for [Bini.js](https://bini.js.org): an animated status badge, route inspector, and full-screen error panel with source-mapped stack traces.**

[![npm version](https://img.shields.io/npm/v/bini-overlay?style=flat-square&color=0077FF&label=npm)](https://www.npmjs.com/package/bini-overlay)
[![npm downloads](https://img.shields.io/npm/dm/bini-overlay?style=flat-square&color=00CFFF&label=downloads)](https://www.npmjs.com/package/bini-overlay)
[![license](https://img.shields.io/npm/l/bini-overlay?style=flat-square&color=0077FF)](https://github.com/Binidu01/bini-overlay/blob/main/LICENSE)
![dev only](https://img.shields.io/badge/dev_only-never_in_prod-22c55e?style=flat-square)

---

## Table of Contents

- [Overview](#overview)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Options](#options)
- [The Badge](#the-badge)
- [The Error Panel](#the-error-panel)
- [SSR Error Page](#ssr-error-page)
- [Reporting Errors From Your App](#reporting-errors-from-your-app)
- [Events](#events)
- [Dev Server Endpoints](#dev-server-endpoints)
- [Security](#security)
- [Architecture](#architecture)
- [Packages the plugin loads](#packages-the-plugin-loads)
- [Troubleshooting](#troubleshooting)
- [License](#license)
- [Related](#related)

---

## Overview

`bini-overlay` is a Vite plugin bundle that adds these to a Bini.js dev server:

- A floating **badge** that animates during HMR updates, shows the current route type, and opens a menu with a route inspector and preferences.
- A **red issue pill** that replaces the idle badge when something breaks.
- A full-screen **error panel** with a syntax-highlighted code frame, a source-mapped call stack, and one-click "open in editor".
- An **SSR error page**: when a page request is answered with Vite's HTML error page (for example, when the dev server fails to render the page), the overlay replaces it with a minimal page and shows the error in the panel.
- Vite's built-in error overlay is **turned off** (`server.hmr.overlay = false`), so there is a single error UI. Vite's `vite:error` events are still picked up by this overlay.
- **Locally served fonts** (Inter and Geist) for the overlay UI when the Fontsource packages can be found, with a system font stack as the fallback.

Every plugin is registered with `apply: 'serve'`, so nothing runs in or is injected into production builds.

---

## Installation

Install it as a development dependency:

```bash
npm install bini-overlay --save-dev
```

`bini-overlay` is **ESM only**. Use `import { biniOverlay } from 'bini-overlay'`; `require('bini-overlay')` is not supported. It needs **Node.js 20 or newer** and **Vite 8 or newer**.

The plugin uses Vite's environment API (`server.environments.client`) and loads several other packages from your project when it needs them. See [Packages the plugin loads](#packages-the-plugin-loads) for what each one is used for and what happens when it is missing.

---

## Quick Start

```ts
// vite.config.ts
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import { biniOverlay } from 'bini-overlay'

export default defineConfig({
  plugins: [
    react(),
    biniOverlay(), // returns an array of plugins
  ],
})
```

`biniOverlay()` returns a `PluginOption[]`. Vite flattens nested plugin arrays, so add it to `plugins` as-is, with no spread.

---

## Options

```ts
export interface BiniOverlayOptions {
  /** Hide the floating badge. The error overlay and dev endpoints stay active. */
  disableBadge?: boolean
}
```

`disableBadge` is the only option.

```ts
biniOverlay({ disableBadge: true })
```

Notes:

- The route directory is fixed to `src/app`, resolved against the Vite project root (`config.root`). It is not configurable.
- The Vite `base` is picked up automatically for the script, font, and endpoint URLs and when matching routes. A relative base such as `./` is treated as the root, and an absolute URL base uses its pathname.
- The code-frame theme follows the overlay theme preference: Shiki's `dark-plus` in dark mode and `light-plus` in light mode. Changing the theme re-highlights an open error panel, and a panel reopened after a theme change uses the new theme.
- If you set `server.hmr` to `false` yourself, the plugin leaves your config alone. Otherwise it sets `server.hmr.overlay` to `false`.
- The source file exports `biniOverlay` and the `BiniOverlayOptions` type.

---

## The Badge

The badge is a Shadow DOM widget (host element id `bini-loading-root`) injected as a module script at the end of `<body>`. By default it sits in the **bottom-left** corner, 20px from the edges.

| State | Appearance | Behaviour |
| --- | --- | --- |
| **Loading** | Logo draws itself with a stroke animation | Plays when the badge first appears (until the page has loaded and the animation has finished) and again on each HMR update (`vite:beforeUpdate`) |
| **Idle** | Filled gradient logo | Default state when there are no errors |
| **Error** | Red pill showing `1 Issue` / `N Issues` | Click the count to open the error panel, or the logo to open the menu |

With `disableBadge: true` the badge script is not served or injected. The error panel still works, but the red issue pill is not shown and the `__bini_theme__` event is not dispatched.

### Menu

Click the badge to open the menu. Clicking outside closes it.

| Item | Description |
| --- | --- |
| **Issues** | Shown only when errors exist, with a red count. Click to reopen the error panel. |
| **Route** | Current route type: `Static` (green), `Dynamic` (amber), or `Not Found` (red). It reads `Static` until the first lookup returns. Any other type value from the server is shown as `Not Found`. |
| **Bundler** | Fixed label: `Rolldown`. |
| **Route Info** | Opens the route inspector. |
| **Preferences** | Opens the preferences popover. |

The route type is fetched from `/__bini_route_match` on page load, shortly after client-side navigation (`pushState`, `replaceState`, `popstate`), and after each HMR update.

### Route Info

Shows the current URL path and the matched route as a tree:

- The first row, `app`, lists the **file names** of the matching layouts as chips. On the root route (`/`) it also lists the page file and any parallel-route slots (shown as `@slot`). The row is omitted when it would have no chips.
- Below it is one row per segment of the matched route pattern, indented by depth. A dynamic route appears as its pattern (for example `:slug`), not the URL value. On non-root routes, the last segment row carries the page file and slot chips.
- Segments get a `dynamic` chip (`:param`), a `catch-all` chip (`*`), or an `optional-catch-all` chip (`**`).
- **Intercepting routes:** when the route has an intercept whose source (`from`) matches the previous client-side route, the page chip shows the intercept file instead of the page file, labelled from the intercept folder down (a folder whose name starts with `(.)`, `(..)`, or `(...)`, for example `(.)photo/page.tsx`). Intercepts only apply after a client-side navigation, so they never show on a fresh page load. Slots and intercepts come from the route's manifest entry and are empty when it has none.
- URLs with no matching route show: "No matching route for `/path`. This URL renders your 404 page."

### Preferences

| Setting | Options | Default |
| --- | --- | --- |
| **Theme** | System, Light, Dark | System |
| **Position** | Bottom Left, Bottom Right, Top Left, Top Right | Bottom Left |
| **Size** | Small (36px), Medium (48px), Large (56px) | Medium |
| **Hide for this session** | Hides the badge and its menus until the tab is closed | Off |
| **Shortcut** | Record any key combination (modifiers: Alt, Ctrl, Meta, Shift); press `Esc` to cancel recording | `Alt+B` |

- Preferences (`theme`, `position`, `size`, `shortcut`) are stored in `localStorage` under `bini-overlay:prefs`.
- The session-hide flag is stored in `sessionStorage` under `bini-overlay:hide-session`.
- The shortcut **toggles** the badge's visibility (and updates the session-hide flag). Pressing a modifier on its own while recording is ignored; recording ends when you press a non-modifier key.
- Held-down keys (auto-repeat) do not re-trigger the shortcut, and key events with no `key` value (some browser autofill and password-manager events) are ignored instead of throwing.
- On macOS, `Option+<letter>` types a symbol or a dead key, so the physical key is used for those combinations. `Alt+B` therefore works on a Mac too.
- Stored preferences are validated on load; an unknown theme, position, or size falls back to its default.
- The theme preference also drives the error panel (which reads the same `localStorage` entry) and is broadcast through the `__bini_theme__` window event.
- Hiding affects only the badge and its menus. The error panel still opens when an error occurs.

---

## The Error Panel

The error script is injected at the start of `<head>` and creates the panel lazily on the first error. It is rendered as regular DOM (container id `__bini_ov__`, panel root id `__bini_root`), not inside the badge's Shadow DOM.

### Layout

| Section | Description |
| --- | --- |
| **Top tab (left)** | Previous / next buttons with an `n / total` counter |
| **Top tab (right)** | Static `Bini.js Rolldown` label |
| **Header** | Error type chip, copy button, and close button |
| **Message** | Cleaned headline in red, with any extra message lines below it |
| **Code Frame** | File icon, `file (line:column)` (the `:column` part is omitted when no column is known), open-in-editor button (only when the file is known), and the source lines |
| **Call Stack** | Application frames, plus a toggle for ignore-listed framework frames |
| **Component Stack** | React component hierarchy, when provided with the error |
| **Footer** | "Was this helpful?" thumbs up / down (kept in memory only, per error, and not sent anywhere) |

### Error types

The header chip is derived from the error. Rules are checked in this order, and the first match wins. Message patterns are case-insensitive.

| # | Label | When |
| --- | --- | --- |
| 1 | `SSR Error` | The error came from the [SSR error page](#ssr-error-page) |
| 2 | `Runtime Error` | The error was reported with type `runtime` (the default for `__bini_error__` events) |
| 3 | `Unhandled Rejection` | The error's name is `Unhandled Rejection`. For a rejected promise this is the case only when the rejection reason has no name of its own (for example, a rejected string). A rejected `Error` keeps its own name |
| 4 | `Parse Error` | Message matches `SyntaxError`, `PARSE_ERROR`, `Unexpected token`, or `Expected` |
| 5 | `Build Error` | Message matches `Transform failed` or `Build failed` |
| 6 | `Type Error` | Message matches `TypeError`, or the error's name is `TypeError` |
| 7 | `Runtime Error` | Message matches `Element type is invalid`, `Cannot read`, `is not a function`, or `is not defined` |
| 8 | *the error's own name* | Any other `name` except `Plugin Error` and `Vite Error` (for example `ReferenceError`) |
| 9 | `Build Error` | Fallback |

### Code frame

- Read from disk through `/__bini_code_context`: **five lines**, two before and two after the failing line.
- The failing line is marked with `>` in the gutter and a red row highlight. When a column is known, a `^` caret line is drawn beneath it. A missing column is never shown as `:0`.
- **Columns are 1-based**, like your editor and browser stack traces. Vite and Rollup report 0-based columns, so the overlay adds 1 to the `loc.column` of `vite:error` events and of Vite's SSR error page. The caret and the `:column` shown in the header therefore match the column your editor shows.
- Highlighting is attempted in this order:
  1. **The dev server**, using `shiki` (a dependency of `bini-overlay`; a copy installed in your project is used first). Each line is highlighted on its own, with the language chosen from the file extension (`tsx`, `typescript`, `jsx`, otherwise `javascript`) and the theme set to `dark-plus` or `light-plus`. The colours arrive together with the code lines, so the frame opens already highlighted, and `shiki` is warmed up when the dev server starts so the first error is not slower than later ones.
  2. **Plain text**, if `shiki` cannot be loaded.
- `.tsx` / `.jsx` files show the React icon, `.ts` the TypeScript icon, and `.js` the JavaScript icon. Other extensions (such as `.mjs`) show no icon.

The plain-text form of a frame (as written by the copy button) looks like this:

```text
   9 | function Greeting() {
  10 |   const user = getUser()
> 11 |   const name = user.name
     |                ^
  12 |   return <h1>Hello, {name}!</h1>
  13 | }
```

### Call stack

- Frames are parsed from `at fn (url:line:column)` lines. Lines that mention `vite:oxc` are skipped. If a stack has no application frames but the error carries a file and line, a single frame is synthesized from that location.
- **Application frames** (up to 10) are clickable and open your editor at that line.
- **Framework frames** (up to 20) are collapsed behind a "Show N ignore-listed frame(s)" toggle and are not clickable. A frame counts as framework code when its URL involves `chunks/node.js`, Vite internals (`/node_modules/vite/`, `/node_modules/.pnpm/vite@`, `/@vite/client`), `rolldown`, or `node:internal`, or when the function name contains `transformWithOxc`, `viteTransformMiddleware`, `EnvironmentPluginContainer`, `loadAndTransform`, or `TransformPluginContext`.
- Each frame's URL is first reduced to a path (a `file://` prefix, the `http(s)://host` origin, and any query string are removed). Frames are then resolved to original source through `/__bini_sourcemap` when the path looks like a source file (`.ts`, `.tsx`, `.js`, `.jsx`, `.mjs`, `.cjs`, `.vue`, `.svelte`, or under `/src/`). Paths starting with `data:`, `vite:`, `/@`, `/node_modules/`, or `chunks/` are never mapped, nor are `<anonymous>` frames or top-level script files such as `/entry.js` that are not under `/src/`. Server-side (SSR) stacks are not remapped.

### Copy button

Copies a Markdown summary to the clipboard:

```text
## Error Type
<type>

## Error Message
<headline>
<detail lines>

at (<file>:<line>:<column>)

    at fn (file:line)      <- application frames only

## Code Frame
<plain-text code frame, see above>

Bini.js (Rolldown)
```

The `at (...)` line is included only when the error has a file, and the Code Frame section only when a code frame was loaded.

### Error handling

Errors are captured from:

- `window` `error` events (the overlay calls `preventDefault()`). When the event has a file, its file, line, and column are mapped back to your source through `/__bini_sourcemap`
- `unhandledrejection` events (the overlay calls `preventDefault()`). When there is no file, a `module '…'` path in the message (line 1) is used, otherwise the first application frame of the stack
- `__bini_error__` custom events, from your own error boundaries and from the [SSR error page](#ssr-error-page). A comment in the source says the router also reports client runtime errors this way.
- Vite's `vite:error` HMR event (named `Build Error` when the error has an id, otherwise `Vite Error`; a payload with only a `message` is also accepted and named `Build Error`)

Processing rules:

- **Browser noise is ignored:** the harmless `ResizeObserver loop` notifications and errors that come from browser extensions (`chrome-extension://`, `moz-extension://`, `safari-web-extension://`, and similar) are not shown, and the overlay does not call `preventDefault()` for them.
- **De-duplication:** two errors with the same file (or id), line, and first 100 characters of message count as one. A duplicate is ignored and does not move the panel selection.
- **Prioritisation:** errors are sorted by rank. Rank 0: messages containing `PARSE_ERROR` or `Expected`. Rank 1: `Transform failed`. Rank 2: other "real" errors, meaning messages containing `Unexpected token`, `SyntaxError`, `TypeError`, or `ReferenceError`, errors from the `vite:oxc` plugin, and runtime-type errors. Rank 3: everything else. A newly added error resets the panel to the first error.
- **Cascade filtering:** `Failed to fetch dynamically imported module`, `Failed to resolve import`, `Failed to load module`, `Loading chunk`, and `ChunkLoadError` are dropped while a real error exists, and are removed when a real error arrives.
- **Message cleaning:** `vite:oxc` / `vite:` prefixes, non-ASCII characters, a leading `[plugin]` tag, box-drawing / gutter lines, and lines mentioning `NextJs` or `Turbopack` are stripped. The first remaining line becomes the headline and the rest become detail lines.

### Error lifecycle

```text
1. Error occurs    -> badge becomes a red pill and the panel opens
2. Multiple errors -> navigate with prev/next; duplicates are merged
3. You fix it      -> HMR update arrives, resolved errors are cleared
4. All clear       -> panel closes and the badge returns to idle
```

| HMR event | Behaviour |
| --- | --- |
| `vite:error` | Adds the error, shows the pill, and opens the panel |
| `vite:beforeUpdate` | Removes errors belonging to the updated modules (all errors when the update lists none) and starts the badge loading animation. Closes the panel if nothing remains. |
| `vite:afterUpdate` | Clears every remaining error, closes the panel, returns the badge to idle, and dispatches `__bini_clear_errors__` |

### Unrecoverable errors

The close button is hidden when the page looks unrecoverable:

- the current error is a runtime error that carries a component stack, or
- no element that is a direct child of `<body>` and has an `id` (other than the overlay and the badge) is visible, **and** `#root` (or, failing that, `#app`) is missing or has no child elements.

The panel then stays up until a successful HMR update recovers the page, so you never end up staring at a blank screen.

---

## SSR Error Page

When a page request fails on the dev server, Vite answers with its own HTML error page. The `bini-overlay:ssr` plugin intercepts those responses so the error shows up in the same panel as every other error.

**What it intercepts.** An HTML navigation: a `GET` or `HEAD` request that accepts `text/html`, whose path (after the Vite `base` is removed) does not start with `/@`, `/src/`, `/node_modules/`, `/__`, or `/api` (exactly or followed by `/`), and does not end in a known asset extension (such as `.js`, `.css`, `.png`, or `.json`). A dotted path with any other ending, such as `/docs/v1.2`, is still treated as a page. If the response body passed to `res.end()` is an HTML document containing `new ErrorOverlay(`, `vite-error-overlay`, `__vite_error__`, `vite:error`, or `data-vite-dev-id="__vite_error`, it is replaced.

What it does:

1. Extracts the message, stack, file, line, and column (converted from Vite's 0-based value to 1-based) from Vite's page (the `ErrorOverlay` data, the `window.__vite_error__` data, the `<title>`, a `<pre>` block, or the first `file.ext:line:column` it finds). When nothing yields a message it uses `SSR render failed.`
2. Reads your project's `index.html` (re-read whenever its modification time changes; a minimal template is used if it cannot be read) and runs it through Vite's HTML transforms, so the overlay and badge scripts are included. If the transform fails, the untransformed template is used.
3. Inserts an inline script and a hidden `<pre data-bini-ssr-error>` marker before `</head>`, and replaces `<div id="root">...</div>` with a short "Server render error" placeholder.
4. Responds with status `500` and `Content-Type: text/html; charset=utf-8`.

The inline script stores the error on `window.__bini_ssr_error__` and dispatches a `__bini_error__` event with it (name `SSR Error`, runtime type). It fires immediately when the overlay is already initialized; otherwise it waits for the overlay's `__bini_ready__` event, and fires anyway after 300 ms if the overlay never reports ready. When the overlay loads later, it also picks up `window.__bini_ssr_error__` itself, and a duplicate of the same error is dropped.

A comment in the source says `bini-router`'s dev middleware can answer with an SPA shell plus an inline bridge script of its own; the overlay handles that payload through the same `__bini_error__` event.

Because the placeholder is a visible element with child elements inside `#root`, this panel can be closed. Fix the error and reload the page.

---

## Reporting Errors From Your App

Uncaught errors and unhandled rejections are captured automatically. To route errors from a React **error boundary** into the overlay, dispatch a `__bini_error__` event:

```tsx
componentDidCatch(error: Error, info: React.ErrorInfo) {
  window.dispatchEvent(
    new CustomEvent('__bini_error__', {
      detail: {
        name: error.name,
        message: error.message,
        stack: error.stack,
        componentStack: info.componentStack,
        type: 'runtime',
      },
    }),
  )
}
```

The `detail` object accepts these fields:

| Field | Type | Description |
| --- | --- | --- |
| `message` | `string` | Error message |
| `name` | `string` | Error name (default `Runtime Error`) |
| `stack` | `string` | Stack trace, source-mapped when possible |
| `componentStack` | `string` | Optional React component stack |
| `file` / `line` / `column` | `string` / `number` / `number` | Optional. `column` is 1-based. When `file` is omitted, a `module '…'` path in the message (line 1) is used, otherwise the first application frame of the stack. |
| `type` or `_type` | `string` | Defaults to `runtime`. Any `runtime` error is labelled `Runtime Error` unless it is an SSR error. |

---

## Events

| Event (on `window`) | Direction | Description |
| --- | --- | --- |
| `__bini_error__` | You → overlay | Report an error (see above) |
| `__bini_clear_errors__` | Overlay → you | Fired after every HMR update, once errors are cleared. Use it to reset an error boundary. |
| `__bini_theme__` | Overlay → you | Fired when the resolved theme is applied or changes. `detail` is `'light'` or `'dark'`. Only dispatched when the badge is enabled. |
| `__bini_ready__` | Overlay → you | Fired once, after the overlay's listeners are attached. The [SSR error page](#ssr-error-page) waits for it before reporting. |

```tsx
useEffect(() => {
  const reset = () => setHasError(false)
  window.addEventListener('__bini_clear_errors__', reset)
  return () => window.removeEventListener('__bini_clear_errors__', reset)
}, [])
```

The scripts also set a few internal globals (`__bini_initialized`, `__bini_show_overlay`, `__bini_set_error_count`, and `__bini_ssr_error__` on the SSR error page) so the badge and the error panel can talk to each other. Treat them as internal.

---

## Dev Server Endpoints

The plugins register the following middleware on the Vite dev server. They exist only during `vite dev`. Each route is mounted both under the Vite `base` and without it.

| Endpoint | Query | Purpose |
| --- | --- | --- |
| `/__bini_code_context` | `file`, `line`, optional `theme` | Returns `{ lines }`: the failing line plus two lines either side, formatted `<marker><number>: <text>`, with the failing line's marker being `>>>`. When `theme` is `dark-plus` or `light-plus` and `shiki` can be loaded from the project, it also returns `html`, one highlighted HTML string per line. Percent-encoded paths are decoded first. Files are cached by modification time (up to 64 entries). Responds `400` for a missing file or an invalid line and `404` when the file does not exist or is not inside the project root (both with `{ lines: [] }`). |
| `/__bini_sourcemap` | `file`, `line`, `column` | Maps a transformed position back to the original source using the client module graph's source map. Returns `{ file, line, column }`. Responds `400` for a missing file or invalid line, and `404` / `503` when it cannot map (no source map, no mapping, or `@jridgewell/trace-mapping` unavailable). |
| `/__bini_open_editor` | `file`, `line`, `column` | Opens a file in your editor via `launch-editor`. Responds `204` on success, `400` for a missing `file`, `404` if the file is missing or outside the project root, and `503` if `launch-editor` is not installed. |
| `/__bini_route_match` | `path` | Returns `{ type, path, routePath }`, where `type` comes from `bini-router`'s `matchManifestRoute()` (the badge colors `static`, `dynamic`, and `not_found`). |
| `/__bini_route_info` | `path` | Returns `{ path, type, segments, layouts, pageFile, parallel, intercepts }` for Route Info. For a match, `path` is the matched route pattern; for `not_found` it is the request path and the other fields are empty. |
| `/__bini_overlay/overlay.js`, `/__bini_overlay/badge.js` | n/a | The error panel and badge scripts (`badge.js` is not registered when `disableBadge` is set). Served with `Cache-Control: no-cache`. |
| `/__bini_overlay/fonts.css` | n/a | The combined Inter / Geist `@font-face` CSS (empty when no font package was found). Served with `Cache-Control: no-cache`. |
| `/__bini_font/<font>/<file>` | n/a | Serves the Inter / Geist `.woff2` / `.woff` files from the Fontsource packages with a one-year immutable cache header. |

The two route endpoints build a manifest from `src/app` with `bini-router`'s `generateRouteManifest()` and cache it for 200 ms, so a route you just added or removed shows up on the next lookup after that. The Vite `base` is stripped from the incoming path before matching. The code context, source map, open-editor, and route endpoints respond with `500` and `{ "error": "Internal error" }` if the handler throws (for example, when `bini-router` cannot be loaded).

### Editor detection

Opening a file is delegated to [`launch-editor`](https://www.npmjs.com/package/launch-editor), which chooses the editor. The file is opened at `file:line:column`. If the editor cannot be launched, a `[bini-overlay] Could not open your editor` warning is printed to the dev server console.

### Fonts

The overlay UI uses **Inter** and **Geist** variable fonts. When the dev server config resolves, the plugin looks for each package's `index.css` (`@fontsource-variable/inter` and `@fontsource-variable/geist`), first from your project, then from `bini-overlay` itself, then directly in `node_modules`, and rewrites its font URLs to `<base>/__bini_font/...`. It then adds a `<link rel="stylesheet">` for `/__bini_overlay/fonts.css` at the start of `<head>`. If neither package is found, no stylesheet is added and the overlay uses a system font stack.

---

## Security

The overlay exposes file-reading and process-launching endpoints, so they are locked down:

- **Same-origin only.** `/__bini_code_context`, `/__bini_sourcemap`, `/__bini_open_editor`, `/__bini_route_match`, `/__bini_route_info`, and the `/__bini_overlay/*` scripts and stylesheet check `Sec-Fetch-Site` (allowing `same-origin` and `none`). Without that header, a request with no `Origin` is allowed, and otherwise the `Origin` host must equal the `Host` header. Cross-origin requests receive `403`. The font files under `/__bini_font` are not origin-checked.
- **Project-root confinement.** `/__bini_code_context` and `/__bini_open_editor` accept a file system path, a URL, or a root-relative path, resolve it, and respond `404` if it falls outside the Vite project root or does not exist.
- **Fonts are confined too.** `/__bini_font` only serves `.woff2` / `.woff` files that sit inside the matching Fontsource package's `files` directory.
- **Dev server only.** Every plugin uses `apply: 'serve'`; none run in `vite build`.

---

## Architecture

`biniOverlay()` returns five cooperating plugins, in this order:

| Plugin | Role |
| --- | --- |
| `bini-overlay:font` | Serves Inter / Geist from Fontsource at `/__bini_font` and `/__bini_overlay/fonts.css`, and links that stylesheet at the start of `<head>` |
| `bini-overlay:api` | Registers the dev endpoints: code context, source maps, open-in-editor, and route match / info (via `bini-router`) |
| `bini-overlay:error` | Disables Vite's built-in error overlay, serves the error panel script, and injects it as a module script at the start of `<head>` |
| `bini-overlay:ssr` | Runs after other plugins (`enforce: 'post'`). Replaces Vite's HTML error page for page requests with a fallback page that reports the error to the panel (see [SSR Error Page](#ssr-error-page)) |
| `bini-overlay:badge` | Badge, menu, Route Info, and preferences, injected as a module script at the end of `<body>` (neither served nor injected when `disableBadge` is set) |

The badge and error scripts are served by the dev server rather than bundled through Vite, so Vite does not transform them and `import.meta.hot` is unavailable inside them. Each script starts with a small header that creates its own HMR context with `createHotContext` from `<base>/@vite/client`.

---

## Packages the plugin loads

The plugin resolves these packages from your project root first (so they work under pnpm's strict layout), and falls back to a normal import from its own location.

| Package | Used for | When it is missing |
| --- | --- | --- |
| [`bini-router`](https://www.npmjs.com/package/bini-router) | Route type and Route Info. Needs `generateRouteManifest` and `matchManifestRoute`. Loading starts when the dev server starts | The route endpoints respond `500` and the badge keeps its default route label |
| `launch-editor` | Open in editor | `/__bini_open_editor` responds `503` with the hint `Run: npm i launch-editor` |
| `@jridgewell/trace-mapping` | Mapping stack frames to original sources (loaded on first lookup) | `/__bini_sourcemap` responds `503` and frames keep their raw positions |
| `shiki` | Server-side syntax highlighting of the code frame | Plain text |
| `@fontsource-variable/inter`, `@fontsource-variable/geist` | Overlay fonts, served locally | The overlay uses a system font stack |

The plugin also imports `simple-icons` (for the React, TypeScript, and JavaScript file icons) and the type definitions of `vite` and `bini-router`.

**Network access:** none. Highlighting and fonts are served locally from the dev server. If `shiki` cannot be loaded the overlay still works with plain-text code frames.

---

## Troubleshooting

### The overlay doesn't appear

- Make sure you're running the dev server (`npm run dev`), not a production build.
- Confirm `biniOverlay()` is in the `plugins` array of `vite.config.ts`.
- Confirm the package is installed.

### Code frames have no colours

`shiki` ships with `bini-overlay`, so highlighting needs no extra install and works offline. If it cannot be loaded, frames render as plain text. To check it, open `/__bini_code_context?file=src/main.tsx&line=1&theme=dark-plus` in the browser; the response should contain an `html` array.

### Route type or Route Info doesn't work

The route endpoints respond with `500` when `bini-router` cannot be loaded from your project, or when it does not export `generateRouteManifest` and `matchManifestRoute`. The dev server still starts. Check that `bini-router` is installed in your project and check the terminal for errors.

### Route type or Route Info shows "Not Found" everywhere

- Check that your routes live in `src/app` (relative to the Vite project root), which is the directory `bini-overlay` scans.
- Check the terminal for a `bini-router` error. The manifest can't be built until it is fixed.

### A page request shows "Server render error"

That is the [SSR error page](#ssr-error-page): the dev server failed while answering the page request, and the full message, stack, and code frame are in the error panel. Fix the error and reload.

### Stack frames point at transformed code, not my source

Frames are mapped through Vite's module graph, so a frame can only be resolved if that module has been transformed and has a source map, and `@jridgewell/trace-mapping` can be loaded. Other frames keep their raw positions.

### Clicking a stack frame does nothing

Only application frames are clickable. Check the dev server terminal for the `Could not open your editor` warning. If `launch-editor` is not installed, the endpoint responds `503`; run `npm i launch-editor`.

### `403 Forbidden` from `/__bini_*` endpoints

The endpoints reject cross-origin requests. If the dev server is behind a proxy on a different origin, open it directly instead. Paths outside the project root are rejected with `404`.

### The badge is missing

It may be hidden for the session. Press your shortcut (default `Alt+B`) to bring it back, or check that `disableBadge` isn't set.

### The shortcut does nothing

Open Preferences and record the shortcut again; another extension or the operating system may be using the same combination. Modifier-only shortcuts are not supported.

### The overlay stays open after I fix the error

The panel closes on `vite:afterUpdate`. If the page crashed so hard that nothing renders, the close button is hidden until an update recovers it. Also check the terminal for a build error that is still failing.

---

## License

MIT © [Binidu Ranasinghe](https://bini.js.org)

---

## Related

- [Bini.js](https://bini.js.org): The React framework for cross-platform apps
- [bini-router](https://www.npmjs.com/package/bini-router): File-based routing for Bini.js
- [bini-ssg](https://www.npmjs.com/package/bini-ssg): Static site generation for Bini.js
- [bini-server](https://www.npmjs.com/package/bini-server): Production server for Bini.js
- [bini-deploy](https://www.npmjs.com/package/bini-deploy): Zero-config deployment for Bini.js
