---
name: webcontents-navigation
description: Use when controlling page content or navigation in Electron — webContents.loadURL/loadFile, executeJavaScript, webContents.send, setWindowOpenHandler, printToPDF, capturePage, setZoomFactor, openDevTools; events will-navigate, will-frame-navigate, will-redirect, did-navigate, did-finish-load, did-fail-load; webFrame vs webFrameMain (event.senderFrame), window.open/BrowserWindowProxy, <webview> vs WebContentsView, ou bloquer navigation off-origin, intercepter window.open, allow-list popups, did-fail-load errorCode.
---

# WebContents & Navigation

## Overview
Every page in Electron is driven by a `webContents` (owned by a `BrowserWindow`, `WebContentsView`, or `<webview>`). The main process steers it — load URLs, run JS, print, zoom, capture — and listens to a fixed **navigation lifecycle** (`did-start-navigation` → `will-navigate` → `did-navigate` → `did-finish-load`) to gate and observe where the page goes.

## When to use
- Loading content (`loadURL`/`loadFile`), running `executeJavaScript`, or pushing data with `webContents.send`.
- Intercepting popups via `setWindowOpenHandler` and blocking off-origin navigation in `will-navigate`/`will-frame-navigate`.
- Printing (`printToPDF`), screenshots (`capturePage`), zoom, or DevTools control.
- Identifying *which frame* triggered IPC — `event.senderFrame` (a `webFrameMain`).
- Embedding third-party content — prefer `WebContentsView` over the discouraged `<webview>` tag.

**When NOT to use:** for IPC mechanics (`invoke`/`handle`/`contextBridge`) see `process-model-ipc`; for the security rationale behind these guards see `security`.

## Quick reference
| API | Purpose |
|---|---|
| `contents.loadURL(url[, opts])` / `loadFile(path)` | Load remote / local content (Promise). |
| `contents.executeJavaScript(code[, userGesture])` | Run JS in the page → `Promise<any>`. |
| `contents.send(channel, …args)` | Push IPC to this page's renderer. |
| `contents.setWindowOpenHandler(handler)` | Decide every `window.open` → `{action:'deny'\|'allow'}`. |
| `contents.printToPDF(opts)` / `capturePage([rect])` | PDF `Promise<Buffer>` / screenshot `Promise<NativeImage>`. |
| `contents.setZoomFactor(f)` / `openDevTools()` | Main-side zoom / DevTools. |
| `'will-navigate'` / `'will-frame-navigate'` | Cancelable: fires before top-level / any-frame nav. |
| `'will-redirect'`, `'did-navigate'`, `'did-finish-load'`, `'did-fail-load'` | Redirect / committed / loaded / failed (`errorCode`). |
| `webFrame` (renderer) | Per-frame zoom, `setSpellCheckProvider`, `insertCSS`, `executeJavaScript`. |
| `webFrameMain` (main) | `event.senderFrame`, `frame.url`/`origin`/`send`. |

## Example
```js
// main.js — allow-list popups, and block any navigation off our origin.
const { app, BrowserWindow, shell } = require('electron')

const ALLOWED = 'https://app.example.com'

app.whenReady().then(() => {
  const win = new BrowserWindow({ webPreferences: { /* sandbox + isolation defaults */ } })
  win.loadURL(ALLOWED)
  const wc = win.webContents

  // 1) window.open / target=_blank: deny by default, open trusted links externally.
  //    The handler runs in the MAIN process, so it has final say.
  wc.setWindowOpenHandler(({ url, disposition }) => {
    if (url.startsWith(ALLOWED + '/')) {
      // Let Electron create the child window, but harden its options.
      return { action: 'allow', overrideBrowserWindowOptions: { autoHideMenuBar: true } }
    }
    if (/^https:\/\//.test(url)) shell.openExternal(url) // safe external link
    return { action: 'deny' } // everything else is refused
  })

  // 2) Navigation guard: cancel anything that leaves our origin.
  //    will-frame-navigate covers iframes too (will-navigate is main-frame only).
  //    Signature is (details) — details is the Event; url/isMainFrame live on it.
  wc.on('will-frame-navigate', (details) => {
    if (new URL(details.url).origin !== ALLOWED) {
      details.preventDefault() // navigation is blocked
      if (details.isMainFrame) shell.openExternal(details.url)
    }
  })

  // 3) Observe outcomes. did-fail-load gives a Chromium errorCode (e.g. -106 = no internet).
  wc.on('did-fail-load', (_e, errorCode, errorDescription, validatedURL) => {
    console.error(`load failed ${errorCode} ${errorDescription} @ ${validatedURL}`)
  })
})
```

## Common mistakes
- **Returning `{ action: 'allow' }` by default** in `setWindowOpenHandler`, or omitting the handler — every `window.open`/`_blank` then spawns an uncontrolled window. Deny by default.
- **Guarding only `will-navigate`** — it fires for the *main frame* only. Use `will-frame-navigate` to also cover iframe navigations; neither catches in-page `pushState` (that's `did-navigate-in-page`, not cancelable).
- **`executeJavaScript` before the page is ready** — call it after `did-finish-load`/`dom-ready`; the returned Promise rejects on a thrown error.
- **Confusing `webFrame` and `webFrameMain`** — `webFrame` is renderer-side (current frame's zoom/spellcheck); `webFrameMain` is main-side and is what `event.senderFrame` returns. Validate `event.senderFrame.url` before privileged IPC.
- **Reaching for `<webview>`** — the docs say *do not use it* (unstable, architecture in flux) and it needs `webviewTag: true`. Prefer `WebContentsView`.

## Reference
Full API tables: [reference.md](reference.md)
