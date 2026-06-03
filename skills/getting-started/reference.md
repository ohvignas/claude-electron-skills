# Getting Started with Electron — API reference (Electron 42)

Source: `https://www.electronjs.org/docs/latest/tutorial/tutorial-prerequisites`, `.../tutorial/tutorial-first-app`, `.../tutorial/tutorial-preload`, `.../tutorial/tutorial-packaging`, `.../tutorial/tutorial-publishing-updating`, `.../tutorial/process-model` — pinned to Electron 42 (stable v42.3.2). The `/tutorial/quick-start` and `/tutorial/introduction` slugs return **404**; their content now lives in `tutorial-first-app` (scaffolding) and `process-model` (mental model), used here instead.

## Anatomy of an Electron app

### Directory layout (minimal)
```text
my-electron-app/
├── package.json     # "main" points at the main-process entry script
├── main.js          # MAIN process — Node.js, app lifecycle, creates windows
├── preload.js       # PRELOAD — bridges main↔renderer via contextBridge
└── index.html       # RENDERER — the web page loaded into a BrowserWindow
```
`node_modules/` (incl. `electron`) is created by `npm install`. There is no required folder structure — only `package.json` `"main"` is load-bearing.

### The three roles
| Part | Runtime | Can `require` Node? | Responsibility |
|---|---|---|---|
| **Main process** | Node.js | Yes (full Node + native modules) | One per app. Entry point named by `package.json` `"main"`. Owns app lifecycle (`app`), creates/destroys windows (`BrowserWindow`), accesses native desktop APIs, menus, dialogs. |
| **Renderer process** | Chromium | No (by default, with `contextIsolation`) | One per `BrowserWindow`. Renders HTML/CSS/JS. No direct `require` or Node APIs — security boundary. |
| **Preload script** | Chromium + Node subset | Yes (limited Node + Electron) | Runs **before** the renderer's web content loads. Shares the window but has Node access; uses `contextBridge.exposeInMainWorld()` to safely expose APIs and `ipcRenderer` helpers to the page. |

### The `main` field
`package.json` `"main"` names the script Electron runs as the **main process** (defaults to `index.js` if omitted). When you launch `electron .`, Electron reads `"main"` and executes that file in a Node.js environment. The `"start": "electron ."` script is the conventional way to run it via `npm start`.

## `app` module — startup essentials
| Signature | Returns | Notes |
|---|---|---|
| `app.whenReady()` | `Promise<void>` | Resolves once Electron has finished initialization. **Create `BrowserWindow`s only after this.** |
| `app.on('window-all-closed', cb)` | — | Fires when every window is closed. Convention: `if (process.platform !== 'darwin') app.quit()` — macOS apps stay running. |
| `app.on('activate', cb)` | — | macOS: emitted when the dock icon is clicked. Re-create a window if `BrowserWindow.getAllWindows().length === 0`. |
| `app.quit()` | — | Quits all windows and exits. |

## `BrowserWindow` — minimal usage
| Signature | Returns | Notes |
|---|---|---|
| `new BrowserWindow(options)` | `BrowserWindow` | Creates and opens a window (a renderer process). |
| `win.loadFile(filePath)` | `Promise<void>` | Loads a local HTML file relative to the app root. |
| `win.loadURL(url)` | `Promise<void>` | Loads a remote/`file://` URL instead. |
| `BrowserWindow.getAllWindows()` | `BrowserWindow[]` | All open windows; used in the `activate` handler. |

**Key options** (full list in the `windows` skill):
| Option | Type | Purpose |
|---|---|---|
| `width` / `height` | `number` | Initial window size in pixels. |
| `webPreferences.preload` | `string` | Absolute path to the preload script — use `path.join(__dirname, 'preload.js')`. |
| `webPreferences.contextIsolation` | `boolean` | Defaults to `true` since Electron 12; keeps preload and page contexts separate. |

## `contextBridge` (preload) — exposing APIs
| Signature | Returns | Notes |
|---|---|---|
| `contextBridge.exposeInMainWorld(apiKey, api)` | `void` | Exposes `api` on the renderer's `window[apiKey]`. The **only** safe way to give the page privileged data when `contextIsolation` is on. Never expose the whole `ipcRenderer` — wrap specific calls. |

Example exposed values: `process.versions.node`, `process.versions.chrome`, `process.versions.electron`.

## Running the app
| Command | Effect |
|---|---|
| `npm install electron --save-dev` | Installs Electron as a devDependency. |
| `electron .` | Runs the app, executing the `"main"` script from the current directory. |
| `npm start` | Runs the `"start": "electron ."` script. |

**Note:** you need Node.js locally to set up the project, but *Electron does not use your system Node.js to run* — it bundles its own runtime, so end users don't need Node installed.

## Tutorial chain (official docs)
| Step | Page | One-line summary |
|---|---|---|
| 1. Prerequisites | `tutorial/tutorial-prerequisites` | Install Node.js + npm (latest **LTS**), a code editor (VS Code), Git/GitHub; know JS/HTML/CSS. Electron bundles its own Node, so users don't need it. |
| 2. Building your first app | `tutorial/tutorial-first-app` | `npm init` → set `"main": "main.js"` → `npm i -D electron` → write `main.js` (`app.whenReady` + `BrowserWindow` + `loadFile`) and `index.html` → `npm start`. |
| 3. Preload scripts | `tutorial/tutorial-preload` | Wire `webPreferences.preload`; use `contextBridge.exposeInMainWorld()` to expose a safe API (e.g. `versions`) to the renderer under `contextIsolation`. |
| 4. Packaging | `tutorial/tutorial-packaging` | Add **Electron Forge** (`npx electron-forge import` for existing apps); `npm run package` bundles code with the Electron binary, `npm run make` builds OS distributables (DMG/MSI/deb). Code-sign before distributing. |
| 5. Publishing & updating | `tutorial/tutorial-publishing-updating` | `@electron-forge/publisher-github` + `npm run publish` (needs `GITHUB_TOKEN`) pushes to GitHub Releases; `require('update-electron-app')()` enables auto-updates via the free `update.electronjs.org` service. |
