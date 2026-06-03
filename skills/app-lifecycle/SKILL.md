---
name: app-lifecycle
description: "Use when wiring an Electron app lifecycle — app.whenReady(), the window-all-closed/before-quit/activate/second-instance events, single-instance lock (app.requestSingleInstanceLock), standard paths (app.getPath userData/appData/logs), launch-at-login (setLoginItemSettings), Windows Jump List userTasks, app.getAppMetrics, or reading process.versions.electron, process.type, process.resourcesPath, process.defaultApp, command-line switches (appendSwitch). FR/EN: app quitte toute seule, deuxième instance, app stays open on macOS, second-instance not firing, démarrage au login."
---

# App Lifecycle & Process

## Overview
The `app` module is the global controller of an Electron application's lifecycle: it tells you when Chromium is ready, fires events as windows open and the app shuts down, owns the OS-standard paths, and integrates with login items, the dock, and Jump Lists. The `process` object is Node's, augmented with Electron facts (`process.type`, `process.versions.electron`, `process.resourcesPath`).

## When to use
- You are writing the main-process bootstrap and need to wait for readiness (`app.whenReady()` / `ready`).
- You need correct quit semantics: keep the app alive on macOS, quit elsewhere (`window-all-closed`), or block quit to flush state (`before-quit`).
- You need a single running instance and to focus the existing window on relaunch (`requestSingleInstanceLock` + `second-instance`).
- You need a real per-user writable directory (`app.getPath('userData')`) instead of guessing.
- You want launch-at-login (`setLoginItemSettings`), a Windows Jump List (`setUserTasks`), dock badges, or process metrics (`getAppMetrics`).
- You must branch on `app.isPackaged` / `process.defaultApp` or read `process.versions`.

**When NOT to use:** creating/configuring windows (use `BrowserWindow`), IPC, `session`/network, or `autoUpdater` — those are separate modules.

## Quick reference

| API | Purpose |
|---|---|
| `app.whenReady()` → `Promise<void>` | Resolves once Chromium is initialized; create windows here. |
| `'window-all-closed'` | Default quits the app; on macOS keep running. |
| `'before-quit'` (event) | `event.preventDefault()` to abort/flush before shutdown. |
| `'activate'` (macOS) | Re-create a window when the dock icon is clicked with none open. |
| `app.requestSingleInstanceLock([data])` → `boolean` | `false` ⇒ you are the second instance; `quit()`. |
| `'second-instance'` (argv, cwd, data) | Fires in the primary; focus the existing window. |
| `app.getPath(name)` → `string` | `userData`, `appData`, `logs`, `crashDumps`, `temp`, `exe`… |
| `app.setLoginItemSettings(settings)` | Launch at login (macOS/Windows). |
| `app.isPackaged` / `process.defaultApp` | Dev vs production detection. |
| `app.commandLine.appendSwitch(k[,v])` | Add a Chromium switch — **before** ready. |

## Example
```ts
// main.ts — correct single-instance bootstrap.
import { app, BrowserWindow } from 'electron'
import path from 'node:path'

let mainWindow: BrowserWindow | null = null

function createWindow() {
  mainWindow = new BrowserWindow({
    webPreferences: { preload: path.join(__dirname, 'preload.js') },
  })
  mainWindow.loadFile('index.html')
}

// Acquire the lock FIRST. The second instance gets `false`, so it must quit;
// the primary instance receives 'second-instance' instead.
const gotLock = app.requestSingleInstanceLock()
if (!gotLock) {
  app.quit() // exits the duplicate; does NOT emit before-quit
} else {
  app.on('second-instance', (_event, _argv, _cwd) => {
    // User relaunched: surface the window we already have.
    if (mainWindow) {
      if (mainWindow.isMinimized()) mainWindow.restore()
      mainWindow.focus()
    }
  })

  // Create windows only after Chromium is ready, never at module top level.
  app.whenReady().then(createWindow)

  // macOS convention: clicking the dock icon with no windows re-opens one.
  app.on('activate', () => {
    if (BrowserWindow.getAllWindows().length === 0) createWindow()
  })

  // Quit on all-windows-closed everywhere EXCEPT macOS (darwin), where apps
  // stay resident in the menu bar until the user explicitly quits.
  app.on('window-all-closed', () => {
    if (process.platform !== 'darwin') app.quit()
  })
}
```

## Common mistakes
- **Creating windows before `whenReady()`.** Touching `BrowserWindow`/`getPath` too early throws or misbehaves; gate everything behind `app.whenReady()`.
- **Forgetting the macOS quit exception.** Quitting unconditionally on `window-all-closed` breaks the expected macOS behavior; check `process.platform !== 'darwin'`.
- **Not quitting the second instance.** If `requestSingleInstanceLock()` returns `false` you must `app.quit()`; otherwise two copies run and `second-instance` never reaches the primary.
- **Writing to `app.getAppPath()` or `process.resourcesPath`.** Those are read-only (and inside the `app.asar` archive when packaged). Persist user data under `app.getPath('userData')`.
- **`appendSwitch` after ready.** Command-line switches must be registered before the `ready` event to take effect.
- **Hard-coding dev vs prod.** Use `app.isPackaged` (or `process.defaultApp`) rather than `NODE_ENV`.

## Reference
Full API tables: [reference.md](reference.md)
