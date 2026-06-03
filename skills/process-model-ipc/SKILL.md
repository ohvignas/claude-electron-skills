---
name: process-model-ipc
description: Use when wiring Electron's main↔renderer↔preload split or any IPC — ipcMain.handle/ipcRenderer.invoke, ipcRenderer.send/ipcMain.on, webContents.send, MessagePortMain/MessageChannelMain, contextBridge.exposeInMainWorld — or debugging "window.electronAPI is undefined", "ipcRenderer is not defined", contextIsolation/sandbox errors, "An object could not be cloned", senderFrame null, ou "process model", preload, postMessage, exposer une API typée du renderer.
---

# Process Model & IPC

## Overview
Electron splits an app into one privileged **main** process (Node.js, owns `app`, `BrowserWindow`, native APIs) and one **renderer** per window (Chromium, web standards, sandboxed). They never share memory: a **preload** script bridges them, and the only sanctioned way to cross the boundary is **IPC** over named channels.

## When to use
- Calling a native/Node API (filesystem, dialog) from renderer UI code.
- Pushing state from main → a window (menu clicks, progress, push events).
- Exposing a typed API via `contextBridge.exposeInMainWorld`.
- High-throughput or renderer↔renderer streams → `MessageChannelMain`/`MessagePortMain`.
- Errors: `ipcRenderer is not defined`, `window.electronAPI is undefined`, `require is not defined`, `An object could not be cloned`.

**When NOT to use:** renderer-only UI logic — keep it in the renderer; don't round-trip through IPC for what the web platform already does.

## Quick reference
| Pattern | Renderer (via preload) | Main | Direction |
|---|---|---|---|
| Fire-and-forget | `ipcRenderer.send(ch, …)` | `ipcMain.on(ch, (e, …) => …)` | R → M, no reply |
| Request/response | `await ipcRenderer.invoke(ch, …)` | `ipcMain.handle(ch, async (e, …) => result)` | R → M, Promise |
| Push to a window | `ipcRenderer.on(ch, cb)` | `win.webContents.send(ch, …)` | M → R |
| Bridge API | `contextBridge.exposeInMainWorld(key, api)` | — | preload → renderer |
| Ports / streams | `ipcRenderer.postMessage(ch, msg, [port])` | `MessageChannelMain`, `webContents.postMessage` | any ↔ any |

## Example
```js
// main.js — privileged side. Only main can touch dialog/fs.
const { app, BrowserWindow, ipcMain, dialog } = require('electron/main')
const path = require('node:path')

app.whenReady().then(() => {
  // Two-way: invoke ⇄ handle. Return value is auto-wrapped in a Promise.
  ipcMain.handle('dialog:openFile', async (event) => {
    // Validate the sender before doing privileged work (security).
    if (!event.senderFrame || new URL(event.senderFrame.url).protocol !== 'file:') return null
    const { canceled, filePaths } = await dialog.showOpenDialog()
    return canceled ? null : filePaths[0]
  })

  const win = new BrowserWindow({
    webPreferences: {
      preload: path.join(__dirname, 'preload.js')
      // contextIsolation: true and sandbox: true are the defaults — keep them.
    }
  })
  win.loadFile('index.html')
})
```
```js
// preload.js — runs in the renderer BEFORE web content, with bridge access.
const { contextBridge, ipcRenderer } = require('electron/renderer')

// Expose a NARROW, named API. Never hand ipcRenderer itself to the page.
contextBridge.exposeInMainWorld('electronAPI', {
  openFile: () => ipcRenderer.invoke('dialog:openFile')
})
```
```js
// renderer.js — ordinary web code, no Node access. Calls the bridged API.
document.getElementById('btn').addEventListener('click', async () => {
  const filePath = await window.electronAPI.openFile()
  document.getElementById('path').innerText = filePath ?? '(cancelled)'
})
```

## Common mistakes
- **Exposing `ipcRenderer` directly** (`exposeInMainWorld('api', ipcRenderer)` or `{ send: ipcRenderer.send }`) — gives the page every channel. Expose specific wrapper functions only.
- **Expecting `window.x = …` in preload to reach the page** — `contextIsolation` (default since Electron 12) keeps preload's `window` separate. Use `contextBridge`.
- **`require`/`ipcRenderer` in the renderer** — renderers are sandboxed (default since Electron 20) with no Node. Route through preload.
- **`An object could not be cloned`** — IPC uses the Structured Clone Algorithm; `WebContents`, DOM nodes, functions, and `Symbol`s aren't transferable. Send plain data, or pass a `MessagePortMain`.
- **Using `send`/`on` for request/response** — prefer `invoke`/`handle`; you get a Promise and no manual reply channel.

## Reference
Full API tables: [reference.md](reference.md)
