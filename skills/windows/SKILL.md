---
name: windows
description: "Use when creating or managing Electron windows — new BrowserWindow, loadFile/loadURL, the ready-to-show + show:false flicker-free pattern, frameless/transparent windows, titleBarStyle/titleBarOverlay, parent/modal windows, win.webContents, or BaseWindow + WebContentsView composition (multiple views in one window, contentView.addChildView). Also BrowserView (deprecated → WebContentsView) and the base View class. FR/EN: fenêtre clignote au démarrage, white flash on launch, fenêtre sans cadre, transparent window, plusieurs vues dans une fenêtre, fenêtre modale."
---

# Windows & Views

## Overview
A window is a native frame; what renders inside it is a `WebContents`. `BrowserWindow` is the common case — one window, one full-size web view. `BaseWindow` + `WebContentsView` is the composition model: one native window hosting several independently-positioned web views (split panes, overlays).

## When to use
- Opening any application window, dialog, splash, or popup (`new BrowserWindow(...)` → `loadFile`/`loadURL`).
- Eliminating the white/grey flash on launch (`show: false` + `ready-to-show`).
- Frameless or transparent chrome (`frame: false`, `transparent: true`, `titleBarStyle`, `titleBarOverlay`).
- Parent/child or modal windows (`parent`, `modal`).
- Hosting **multiple** web views in one window, or precise pixel layout of views → `BaseWindow` + `WebContentsView` via `win.contentView.addChildView`.
- Migrating off the deprecated `BrowserView`.

**When NOT to use:** for `webContents` navigation/IPC internals, `app` lifecycle, or hardening `webPreferences`, see the `process-model-ipc`, `app-lifecycle`, and `security` skills.

**BaseWindow vs BrowserWindow:** use `BrowserWindow` for a single, full-size view (simplest). Use `BaseWindow` + `WebContentsView` only when you need 2+ views composited in one window.

## Quick reference

| API | Purpose |
|---|---|
| `new BrowserWindow(options)` | Create a window; `extends BaseWindow`. |
| `win.loadFile(path[, opts])` → `Promise` | Load local HTML (`query`/`hash`). |
| `win.loadURL(url[, opts])` → `Promise` | Load remote/`file://` URL. |
| `show: false` + `'ready-to-show'` | Render hidden, then `win.show()` — no flash. |
| `backgroundColor: '#fff'` | Set before first paint to avoid white flash. |
| `frame: false` / `titleBarStyle: 'hidden'` | Frameless / custom title bar. |
| `transparent: true` | Transparent bg (Windows needs `frame: false`). |
| `titleBarOverlay: { color, symbolColor, height }` | Window Controls Overlay (Win/Linux). |
| `parent` + `modal: true` | Child/modal window. |
| `win.webContents` (readonly) | The page's `WebContents`. |
| `new BaseWindow(options)` | Bare window, no built-in view. |
| `win.contentView.addChildView(view)` | Mount a `View`/`WebContentsView`. |
| `new WebContentsView([opts])` | A `View` wrapping a `WebContents`. |
| `view.setBounds({x,y,width,height})` | Position a child view (manual layout). |

## Example
```ts
// main.ts — flicker-free BrowserWindow with a secure preload.
import { app, BrowserWindow } from 'electron'
import path from 'node:path'

function createWindow() {
  const win = new BrowserWindow({
    width: 1024,
    height: 768,
    show: false,                 // create hidden so the page can paint off-screen
    backgroundColor: '#1e1e1e',  // matches app bg → no white flash even before show
    webPreferences: {
      preload: path.join(__dirname, 'preload.js'),
      contextIsolation: true,    // isolate preload from the page (default, be explicit)
      nodeIntegration: false,    // no Node globals in the renderer
      sandbox: true,             // OS sandbox the renderer
    },
  })

  // Fires once the page has rendered while hidden — showing now is flash-free.
  win.once('ready-to-show', () => win.show())

  win.loadFile('index.html')
  return win
}

app.whenReady().then(createWindow)

// --- BaseWindow + WebContentsView equivalent (multiple views in one window) ---
// import { BaseWindow, WebContentsView } from 'electron'
// const win = new BaseWindow({ width: 800, height: 600 })
// const view = new WebContentsView({
//   webPreferences: { preload: path.join(__dirname, 'preload.js') },
// })
// win.contentView.addChildView(view)
// view.setBounds({ x: 0, y: 0, width: 800, height: 600 }) // no auto-resize: set bounds yourself
// view.webContents.loadFile('index.html')
```

## Common mistakes
- **Showing the window immediately** (default `show: true`) → white/grey flash. Use `show: false` + `'ready-to-show'`, or set `backgroundColor`.
- **`transparent: true` without `frame: false` on Windows** — transparency is ignored (docs: on Windows it does not work unless the window is frameless). Set it in the constructor.
- **Expecting `WebContentsView` to auto-resize.** Unlike old `BrowserView.setAutoResize`, you must call `view.setBounds(...)` on the window's `'resize'` event yourself.
- **Leaking a `WebContentsView`.** Closing the `BaseWindow` does **not** destroy a child view's `webContents` — call `view.webContents.close()` to free it.
- **Using the deprecated `BrowserView`** (deprecated since 30.0.0) — migrate to `WebContentsView`.
- **Setting `parent`/`modal` after creation** — `modal` requires a `parent` and must be passed at construction.

## Reference
Full API tables: [reference.md](reference.md)
