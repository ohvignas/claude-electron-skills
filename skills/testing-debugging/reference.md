# Testing & Debugging — API reference (Electron 42)

Source: https://www.electronjs.org/docs/latest/tutorial/automated-testing · https://www.electronjs.org/docs/latest/tutorial/testing-on-headless-ci · https://www.electronjs.org/docs/latest/tutorial/application-debugging · https://www.electronjs.org/docs/latest/tutorial/debugging-main-process · https://www.electronjs.org/docs/latest/tutorial/debugging-vscode · https://www.electronjs.org/docs/latest/tutorial/devtools-extension · https://www.electronjs.org/docs/latest/tutorial/repl · https://www.electronjs.org/docs/latest/api/command-line-switches — pinned to Electron 42 (v42.3.2).

> 404 note: the brief's `tutorial/application-debugging` page does **not** document `--remote-debugging-port` or the VS Code `launch.json`. The `--remote-debugging-port` / `--inspect` switches are sourced from the official `api/command-line-switches` page, and the `launch.json` from `tutorial/debugging-vscode` (linked from `tutorial/debugging-main-process`). The headless-CI detail comes from `tutorial/testing-on-headless-ci`. No page truly 404'd; the data was spread across these adjacent official pages.

## Test drivers — entry API & notes

| Driver | Package(s) | Entry API | Notes |
|---|---|---|---|
| **Playwright** (recommended) | `@playwright/test` | `import { _electron as electron } from '@playwright/test'` → `await electron.launch({ args: ['.'] })` | First-class Electron support. Exposes both the Node main process and the renderer DOM. Run with `npx playwright test`. |
| **WebdriverIO** | scaffold via `npm init wdio@latest ./` (choose *Desktop Testing – Electron*); uses `wdio-electron-service` | `wdio.conf.js` → `services: ['electron']`, capability `browserName: 'electron'` + `'wdio:electronServiceOptions'` | Run with `npx wdio run wdio.conf.js`. Access Electron APIs in-test via `browser.electron.execute((electron, ...) => …)`. |
| **Selenium / ChromeDriver** | `electron-chromedriver`, `selenium-webdriver` | `new webdriver.Builder().usingServer('http://localhost:9515').withCapabilities({ 'goog:chromeOptions': { binary } })` | Start the driver first: `./node_modules/.bin/chromedriver` → listens on **port 9515**. `binary` = path to the packaged app's Electron executable. |
| **Custom (Node stdio/IPC)** | none (use any runner, e.g. `ava`) | `childProcess.spawn(electronPath, args, { stdio: ['inherit','inherit','inherit','ipc'] })` | Drive the app over a 4th `'ipc'` stdio channel; gate the in-app message handler behind an env flag (e.g. `APP_TEST_DRIVER`). |

### Playwright `_electron` API

| Member | Returns | Notes |
|---|---|---|
| `electron.launch(options)` | `Promise<ElectronApplication>` | `options.args` — argv passed to Electron (e.g. `['.']`). Also `executablePath`, `env`, `cwd`. |
| `electronApp.firstWindow()` | `Promise<Page>` | The first BrowserWindow as a Playwright `Page` (renderer). |
| `electronApp.windows()` | `Page[]` | All open windows. |
| `electronApp.evaluate(fn[, arg])` | `Promise<R>` | Runs `fn({ app, BrowserWindow, … })` **inside the main process**; returns a serializable result. |
| `electronApp.browserWindow(page)` | `Promise<JSHandle>` | Main-process `BrowserWindow` handle for a renderer `Page`. |
| `electronApp.close()` | `Promise<void>` | Closes the app; always call to avoid orphaned processes. |

## Debugging flags (command-line switches)

| Flag | Effect | Default |
|---|---|---|
| `--inspect[=[host:]port]` | Activate the V8/Node inspector on the **main process**; attach via `chrome://inspect` or VS Code. | `127.0.0.1:9229` |
| `--inspect-brk[=[host:]port]` | Same as `--inspect` but **breaks at the start of the user script** (line 1) so you can attach before any code runs. | `127.0.0.1:9229` |
| `--inspect-publish-uid=stderr,http` | Controls how the inspector WebSocket URL is exposed (stderr and/or `http://host:port/json/list`). | `stderr,http` |
| `--remote-debugging-port=port` | Enables remote debugging over HTTP (Chrome DevTools Protocol / CDP) on `port`. **Dev only — never ship in a release**; it lets any local client control the app. | — |
| `--enable-logging[=file]` | Prints Chromium's logging to stderr (or a file). Env equivalent: `ELECTRON_ENABLE_LOGGING`. Useful for V8 context crashes. | off |
| `--js-flags=flags` | Pass flags straight to V8 (must be set on startup for the main process). | — |

Example: `electron --inspect=9229 your/app` then open `chrome://inspect` and *inspect* the listed target.

## VS Code `launch.json` — debug the main process

```jsonc
{
  "version": "0.2.0",
  "configurations": [{
    "name": "Debug Main Process",
    "type": "node",
    "request": "launch",
    "cwd": "${workspaceFolder}",
    "runtimeExecutable": "${workspaceFolder}/node_modules/.bin/electron",
    "windows": { "runtimeExecutable": "${workspaceFolder}/node_modules/.bin/electron.cmd" },
    "args": ["."],
    "outputCapture": "std"
  }]
}
```

| Key | Purpose |
|---|---|
| `type: "node"` | Use the built-in Node debugger (the main process is Node). |
| `runtimeExecutable` | Path to the local Electron binary; the `windows` block swaps in `electron.cmd`. |
| `args: ["."]` | Equivalent to `electron .` — launch the app from `cwd`. |
| `outputCapture: "std"` | Surface main-process stdout/stderr in the Debug Console. |

## Renderer debugging

| API / action | Notes |
|---|---|
| `win.webContents.openDevTools()` | Open Chrome DevTools for a renderer; the most comprehensive renderer debug tool. |
| `win.webContents.openDevTools({ mode })` | `mode`: `'right'`, `'bottom'`, `'left'`, `'undocked'`, `'detach'`. |
| DevTools **Console** tab | Acts as a REPL for any renderer process. |

## Headless CI (Linux) — Xvfb

Electron needs a display driver; with none, Chromium fails to launch and **no tests run**. Provide a virtual X11 display.

| Tool | Usage | Notes |
|---|---|---|
| **Xvfb** | virtual framebuffer implementing the X11 protocol; do graphics in memory, export `DISPLAY` | Chromium auto-detects `$DISPLAY`; no app config needed. |
| `xvfb-run` | `xvfb-run <test-command>` | Wraps a command with an ephemeral Xvfb display (Linux). |
| **`xvfb-maybe`** (npm) | `xvfb-maybe electron-mocha ./test/*.js` | No-op on Windows/macOS; on headless Linux behaves like `xvfb-run electron-mocha …`. |

| CI | Setup |
|---|---|
| **Travis CI** | Configure Xvfb per Travis docs. |
| **Jenkins** | Use the Xvfb plugin. |
| **CircleCI** | No config — Xvfb and `$DISPLAY` are pre-provisioned. |
| **AppVeyor** (Windows) | No config required. |

## DevTools extensions

| API | Returns | Notes |
|---|---|---|
| `session.loadExtension(path[, options])` | `Promise<Extension>` | `path` = an **unpacked** extension directory (not a `.crx`). Call **after** `app.whenReady()` and **before** loading a page. |
| `session.removeExtension(extensionId)` | `void` | Unload a previously loaded extension. |

```js
const { app, session } = require('electron')
const path = require('node:path'); const os = require('node:os')

app.whenReady().then(async () => {
  const reactDevToolsPath = path.join(
    os.homedir(),
    '/Library/Application Support/Google/Chrome/Default/Extensions/fmkadmapgofadopljbjfkapdkoienihi/4.9.0_0'
  )
  await session.defaultSession.loadExtension(reactDevToolsPath)
})
```

Notes: the returned `Promise<Extension>` must resolve **before** loading a page; extensions do **not** persist between launches; `loadExtension` cannot be called on in-memory (non-persistent) sessions. Verified-working extensions include React Developer Tools, Redux DevTools, and Vue.js devtools.

## Electron REPL

| Command | Notes |
|---|---|
| `./node_modules/.bin/electron --interactive` | Exposes Node's `repl` module with access to Electron's **main-process** modules. Requires Electron as a local dependency. |

Platform: `electron --interactive` is **not available on Windows** (see `electron/electron#5776`). For a renderer REPL, use the DevTools **Console** tab.
