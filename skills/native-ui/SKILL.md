---
name: native-ui
description: "Use when building native desktop UI in Electron — application/context menu, system tray, native dialogs (open/save file, message box, error box), desktop notifications, dark mode, macOS Touch Bar. Covers Menu.buildFromTemplate, Menu.setApplicationMenu, MenuItem roles/accelerators, Tray, dialog.showOpenDialog/showMessageBox/showErrorBox, Notification, nativeImage template images, nativeTheme (shouldUseDarkColors, themeSource), TouchBar. Symptômes : menu vide, tray invisible, accélérateur ignoré."
---

# Native UI: Menus, Tray, Dialogs, Notifications

## Overview
Electron exposes the OS's native chrome — the app menu bar, right-click menus, the system tray/status bar, file/message dialogs, and toast notifications — from the **main** process via the `Menu`, `Tray`, `dialog`, `Notification`, `nativeImage`, `nativeTheme`, and `TouchBar` modules. The renderer never builds these directly; it asks the main process over IPC.

## When to use
- Building an application menu (`Menu.setApplicationMenu`) or a context menu (`menu.popup()`).
- Adding a system tray icon with a context menu (`Tray` + `tray.setContextMenu`).
- Opening native file pickers or alerts (`dialog.showOpenDialog`, `dialog.showMessageBox`, `dialog.showErrorBox`).
- Sending desktop notifications (`new Notification` from main, or the Web `Notification` API in the renderer).
- Reacting to OS dark mode (`nativeTheme.shouldUseDarkColors`, `themeSource`) or driving a macOS `TouchBar`.

**When NOT to use:** for in-window UI widgets (buttons, modals inside your page) — those are plain HTML/CSS in the renderer.

## Quick reference
| API | Purpose |
| --- | --- |
| `Menu.buildFromTemplate(template)` | Build a `Menu` from `MenuItemConstructorOptions[]` |
| `Menu.setApplicationMenu(menu \| null)` | Set the app menu (macOS bar / Win+Linux window menu) |
| `menu.popup([options])` | Show a context menu at cursor/`x,y` |
| `MenuItem` `role` | Built-in action (`copy`, `quit`, `togglefullscreen`, `appMenu`…) |
| `accelerator` | Shortcut string, e.g. `'CmdOrCtrl+S'` |
| `new Tray(image)` + `tray.setContextMenu(menu)` | Status-bar icon + menu |
| `dialog.showOpenDialog(win, opts)` | Native file/dir picker → `Promise<{canceled, filePaths}>` |
| `dialog.showMessageBox(win, opts)` | Native alert → `Promise<{response, checkboxChecked}>` |
| `new Notification(opts).show()` | Desktop toast (main process) |
| `nativeImage.createFromPath(p)` | Load an icon; `iconTemplate.png` → macOS template |
| `nativeTheme.themeSource = 'dark'` | Force theme + sync `prefers-color-scheme` |

## Example
```typescript
// main.ts — all native UI lives in the main process
import { app, BrowserWindow, Menu, Tray, dialog, nativeImage, ipcMain } from 'electron'
import path from 'node:path'

let tray: Tray | null = null
let win: BrowserWindow

function createWindow() {
  win = new BrowserWindow({
    width: 900, height: 600,
    webPreferences: { preload: path.join(__dirname, 'preload.js') },
  })
  win.loadFile('index.html')
}

function buildAppMenu() {
  // Roles do the right thing per-platform (and supply default accelerators).
  const template: Electron.MenuItemConstructorOptions[] = [
    // On macOS the first submenu must be the app menu; `appMenu` builds it for us.
    ...(process.platform === 'darwin' ? [{ role: 'appMenu' as const }] : []),
    {
      label: 'File',
      submenu: [
        { label: 'Open…', accelerator: 'CmdOrCtrl+O', click: () => openFile() },
        { type: 'separator' },
        // `close` on macOS, `quit` elsewhere — process.platform branch avoids a dead item.
        process.platform === 'darwin' ? { role: 'close' } : { role: 'quit' },
      ],
    },
    { role: 'editMenu' }, // undo/redo/cut/copy/paste/selectAll, fully wired
  ]
  Menu.setApplicationMenu(Menu.buildFromTemplate(template))
}

async function openFile() {
  // dialog returns a Promise; pass the parent window to make it modal (sheet on macOS).
  const { canceled, filePaths } = await dialog.showOpenDialog(win, {
    title: 'Open a document',
    properties: ['openFile', 'multiSelections'],
    filters: [{ name: 'Text', extensions: ['txt', 'md'] }],
  })
  if (!canceled) win.webContents.send('files:opened', filePaths)
}

function buildTray() {
  // Name the file *Template.png so macOS auto-inverts it for light/dark menu bars.
  const icon = nativeImage.createFromPath(path.join(__dirname, 'iconTemplate.png'))
  tray = new Tray(icon)
  tray.setToolTip('My App')
  // Tray needs its OWN Menu; on Linux you MUST call setContextMenu (popup isn't reliable).
  tray.setContextMenu(Menu.buildFromTemplate([
    { label: 'Open File…', click: () => openFile() },
    { type: 'separator' },
    { role: 'quit' },
  ]))
}

// Renderer asks main to open the dialog over IPC (renderer can't call `dialog`).
ipcMain.handle('open-file', () => openFile())

app.whenReady().then(() => {
  buildAppMenu()
  buildTray()
  createWindow()
})
```

## Common mistakes
- **Calling `Menu`/`Tray`/`dialog` from the renderer.** These are main-process modules; expose them through `ipcMain.handle` + a `contextBridge` preload, not directly.
- **Tray garbage-collected → icon vanishes.** Keep the `Tray` in a module-scoped variable (`let tray`), not a local.
- **Empty/blank app menu on macOS.** `Menu.setApplicationMenu(null)` removes the default; on macOS the first template entry should be `{ role: 'appMenu' }`.
- **Forgetting `tray.setContextMenu` on Linux** — individual `MenuItem` mutations aren't picked up until you re-set the whole menu.
- **Black/blurry tray icon on macOS** — use a `…Template.png` (monochrome + alpha) and ship `@2x` variants; don't bake in color.
- **Notification doesn't appear** — check `Notification.isSupported()`, keep the instance alive until `'show'`/`'click'` fire, and on Windows set an `app.setAppUserModelId()`.

## Reference
Full API tables: [reference.md](reference.md)
