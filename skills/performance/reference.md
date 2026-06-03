# Electron Performance — API reference (Electron 42)

Source: https://www.electronjs.org/docs/latest/tutorial/performance · https://www.electronjs.org/docs/latest/api/utility-process · https://www.electronjs.org/docs/latest/tutorial/fuses (V8 snapshot fuse) · `electron-mksnapshot` (npm) — pinned to Electron 42 (v42.3.2).

> Note: the brief's `tutorial/snapshots` URL returns **404** in the current docs and has no standalone replacement page; the V8-snapshot facts below are sourced from the official `tutorial/fuses` page and the `electron-mksnapshot` tooling instead.

## The official performance checklist

| # | Recommendation | Symptom it fixes | Fix |
|---|---|---|---|
| 1 | **Carelessly including modules** | A single `require()` spikes startup CPU/heap | Profile each dependency before adding: `node --cpu-prof --heap-prof -e "require('module-name')"`, inspect in DevTools; prefer lightweight alternatives. (Real case: a module loaded a 100,000-line JSON on startup.) |
| 2 | **Loading and running code too soon** | Users wait at launch for features they don't use yet | Move `require()` from top-level into the methods that use them (lazy require); prefer async APIs like `fs.promises.readdir()`; load "just in time". |
| 3 | **Blocking the main process** | Whole app freezes; window won't render or accept input | Move long CPU tasks to `worker_threads`, to a `BrowserWindow`, or (last resort) spawn a dedicated process; avoid synchronous IPC and `@electron/remote`; prefer async Node APIs (`fs.promises` over `fs.readFileSync()`). |
| 4 | **Blocking the renderer process** | No smooth scroll, dropped input, sub-60fps animation | Use `requestIdleCallback()` for low-priority background work; use a `Web Worker` for long CPU-intensive loops. |
| 5 | **Unnecessary polyfills** | Polyfills slower than native; extra bundle weight | Check caniuse.com against Electron's Chromium version; drop libs like `jQuery`; set transpiler (e.g. TypeScript) `target` to the latest ECMAScript Electron supports. |
| 6 | **Unnecessary or blocking network requests** | Slow/connectivity-dependent startup for static assets | Bundle static fonts/icons/data with the app; audit with the DevTools **Network** tab (disable cache + reload); consider `Service Workers` for resource control. |
| 7 | **Bundle your code** | Many `require()` calls, each with overhead | Use a bundler (Webpack, Parcel, rollup.js) that targets both Node.js and browser; pay the `require()` cost once at startup. |
| 8 | **`Menu.setApplicationMenu(null)`** | Default-menu init adds startup overhead | Call `Menu.setApplicationMenu(null)` before `app` is ready when using a custom or frameless menu. |

## Profiling commands & tools

| Tool | Use |
|---|---|
| `node --cpu-prof --heap-prof -e "require('module-name')"` | Generate `.cpuprofile` / `.heapprofile` for a module; load in **Chrome DevTools**. |
| DevTools **Performance** tab | Profile renderer jank (layout/paint/script). |
| DevTools **Network** tab | Find unnecessary startup requests (disable cache, reload). |
| `process.getProcessMemoryInfo()` / `app.getAppMetrics()` | Per-process CPU/memory at runtime (see `app`/`process` docs). |

## `utilityProcess` — offload CPU work off the main process

`utilityProcess.fork()` spawns a child process with Node.js + Message ports, equivalent to Node's `child_process.fork` but launched through **Chromium's Services API**. Use it for CPU-heavy or untrusted work so the main process (UI thread) stays free.

### Methods

| Signature | Returns | Notes |
|---|---|---|
| `utilityProcess.fork(modulePath[, args][, options])` | `UtilityProcess` | `modulePath` = entry script; `args` become `process.argv` in the child. |

### `UtilityProcess` instance

| Member | Type | Notes |
|---|---|---|
| `child.postMessage(message[, transfer])` | `void` | Send a message; optional `MessagePortMain[]` transfer list. |
| `child.kill()` | `boolean` | Gracefully terminates the process. |
| `child.pid` | `Integer \| undefined` | `undefined` until `spawn`, and after `exit`. |

### Events

| Event | Args | Fires when |
|---|---|---|
| `'spawn'` | — | Child process successfully created. |
| `'exit'` | `(code)` | Process terminated. |
| `'message'` | `(message)` | Message received from the child. |
| `'login'` | `(authenticationResponseDetails, authInfo, callback)` | HTTP `401`/`407` challenge — only when created with both `respondToAuthRequestsFromMainProcess: true` and a `session`. |

> Inside the child script, communicate via `process.parentPort` (`process.parentPort.on('message', …)` / `process.parentPort.postMessage(…)`).

### `options`

| Option | Type | Default | Notes |
|---|---|---|---|
| `env` | `Object` | `process.env` | Environment for the child. |
| `execArgv` | `string[]` | `[]` | Args passed to the Node executable. |
| `cwd` | `string` | — | Working directory. |
| `stdio` | `Array \| string` | `'inherit'` | `'pipe'`, `'ignore'`, or `'inherit'` for stdout/stderr. |
| `serviceName` | `string` | `Node Utility Process` | Name shown in process metrics / Task Manager. |
| `allowLoadingUnsignedLibraries` | `boolean` _(macOS)_ | `false` | Allow loading unsigned `.dylib`s. |
| `respondToAuthRequestsFromMainProcess` | `boolean` | `false` | Route HTTP auth challenges to the main process via the `login` event. |

## Renderer-side offloading

| API | Purpose |
|---|---|
| `requestIdleCallback(callback[, options])` | Run low-priority work when the renderer is idle; pass `{ timeout }` to bound the delay. |
| `Web Worker` (`new Worker(url)`) | Run CPU-intensive loops off the renderer's main thread; communicate via `postMessage`/`onmessage`. |
| `Service Worker` | Cache/intercept resource requests to avoid repeat network work. |

## Main-process offloading (Node)

| API | Purpose |
|---|---|
| `worker_threads` (`new Worker(file)`) | In-process Node threads for CPU work; share memory via `SharedArrayBuffer`. |
| `utilityProcess.fork()` | Out-of-process child with the Services API (see above). |
| `child_process.fork/spawn` (async) | Generic subprocess; prefer async, avoid `execSync`/`spawnSync` on main. |

## V8 startup snapshots

V8 snapshots capture an **initialized heap** and load it back to skip heap-initialization cost at startup, improving cold-start performance.

| Item | Identifier / file | Notes |
|---|---|---|
| Snapshot generator | `electron-mksnapshot` (npm) — provides the `mksnapshot` binary | Downloads `mksnapshot` matching your Electron version; supports cross-arch (Linux/Windows/macOS ARM64) via `ELECTRON_MIRROR`. |
| Generate | `mksnapshot file.js --output_dir OUTPUT_DIR` | Bundle your startup code into a single `file.js` first (e.g. with a bundler) since snapshot code can't use the module system at snapshot time. |
| Default snapshot file | `v8_context_snapshot.bin` | Shared by all Electron processes by default. |
| Legacy blob | `snapshot_blob.bin` | Also emitted by `mksnapshot`. |
| Per-process main snapshot | `browser_v8_context_snapshot.bin` | Used by the **main (browser) process** only when the fuse below is enabled. |
| Fuse | `loadBrowserProcessSpecificV8Snapshot` — `FuseV1Options.LoadBrowserProcessSpecificV8Snapshot` (default **Disabled**) | Makes the main process load `browser_v8_context_snapshot.bin`; other processes keep their normal snapshot. Improves security by keeping a `nodeIntegration` snapshot away from renderers. See `electron/electron#35170`. |

### Snapshot build-time limitations
Code that runs while the snapshot is being built executes in a **bare V8 context**, so at snapshot time it must NOT:
- call Node.js, Electron, or DOM/browser APIs (no `require('node:fs')`, no `window`, no `process` I/O) — they don't exist yet;
- perform asynchronous work, timers, or I/O;
- load native modules.

Defer all of the above to runtime (run it after the snapshot is restored, not while capturing it).
