---
name: system-integration
description: Use when touching Electron main-process OS modules — shell (openExternal, openPath, trashItem), clipboard, globalShortcut (register hotkeys), powerMonitor (suspend/resume/lock-screen, getSystemIdleState), powerSaveBlocker (prevent-display-sleep), screen (getPrimaryDisplay, getCursorScreenPoint, scaleFactor), systemPreferences (getAccentColor, getMediaAccessStatus), desktopCapturer (getDisplayMedia), safeStorage (encryptString keychain). FR/EN raccourci global, presse-papier, mettre à la corbeille, empêcher la mise en veille, chiffrer via le trousseau, screen before ready.
---

# OS Integration

## Overview
A grab-bag of **main-process** modules that bridge your app to the operating system: opening files/URLs (`shell`), the system `clipboard`, global hotkeys (`globalShortcut`), power/idle/lock signals (`powerMonitor`, `powerSaveBlocker`), display geometry (`screen`), native theme/permissions (`systemPreferences`), screen-share sources (`desktopCapturer`), and OS-keychain encryption (`safeStorage`). All run in main; expose what the renderer needs over IPC.

## When to use
- Open a file, folder, or `mailto:`/`https:` URL in the OS default app, or move a file to the OS trash (`shell.trashItem`).
- Read/write the clipboard as text, HTML, image, RTF, or bookmark.
- Register a system-wide hotkey that fires even without focus (`globalShortcut.register`).
- React to sleep/wake, AC/battery, or screen lock; detect user idle time (`powerMonitor`).
- Keep the machine awake during a download or video (`powerSaveBlocker`).
- Query displays, DPI `scaleFactor`, or the cursor position (`screen`).
- Read the accent color/appearance, or request camera/microphone access (`systemPreferences`).
- Enumerate screens/windows for `getDisplayMedia` (`desktopCapturer`).
- Encrypt a secret (token, password) at rest using the OS keychain (`safeStorage`).

**When NOT to use:** window creation (`BrowserWindow`), menus/tray, `dialog`, `Notification`, `autoUpdater`, or `session`/net — those are separate modules.

## Quick reference

| API | Purpose |
|---|---|
| `shell.openExternal(url)` → `Promise<void>` | Open URL in default app; validate the URL first. |
| `shell.openPath(path)` → `Promise<string>` | Open file; resolves to `''` or an error string. |
| `shell.trashItem(path)` → `Promise<void>` | Move to OS trash (not permanent delete). |
| `clipboard.writeText(t)` / `readText()` | Plain-text clipboard (sync). |
| `clipboard.write({text,html,image})` | Write multiple formats at once. |
| `globalShortcut.register(accel, cb)` → `boolean` | System hotkey; **after** `whenReady()`. |
| `globalShortcut.unregisterAll()` | Call on `will-quit`. |
| `powerMonitor.getSystemIdleState(sec)` | `'active'`/`'idle'`/`'locked'`/`'unknown'`. |
| `powerSaveBlocker.start('prevent-display-sleep')` → id | Keep awake; `stop(id)` later. |
| `screen.getPrimaryDisplay()` / `getCursorScreenPoint()` | **Only after `ready`.** |
| `systemPreferences.getMediaAccessStatus('camera')` | `'granted'`/`'denied'`/`'not-determined'`… |
| `safeStorage.encryptString(s)` → `Buffer` | OS-keychain encrypt; `decryptString(buf)` back. |

## Example
```ts
// main.ts — global shortcut + clipboard + safeStorage round-trip.
import { app, globalShortcut, clipboard, safeStorage } from 'electron'

app.whenReady().then(() => {
  // globalShortcut MUST be registered after ready. register() returns false if
  // the OS or another app already owns the accelerator — never assume success.
  const ok = globalShortcut.register('CommandOrControl+Shift+C', () => {
    clipboard.writeText('Praxia was here') // sync write to the system clipboard
    console.log('clipboard now:', clipboard.readText())
  })
  if (!ok) console.error('Hotkey registration failed (already taken)')

  // safeStorage uses the OS keychain (Keychain/DPAPI/libsecret). It is only
  // usable after `ready`; on Linux it can be false if no secret store exists.
  if (safeStorage.isEncryptionAvailable()) {
    const secret = 'api-token-123'
    const encrypted = safeStorage.encryptString(secret) // → Buffer, persist this
    // decryptString REQUIRES a Buffer produced by encryptString — not a string.
    const decrypted = safeStorage.decryptString(encrypted)
    console.log('round-trip ok:', decrypted === secret)
  } else {
    console.warn('safeStorage unavailable — store as plaintext is NOT safe')
  }
})

// Hotkeys are a global OS resource: always release them on shutdown.
app.on('will-quit', () => globalShortcut.unregisterAll())
```

## Common mistakes
- **Using `screen`/`powerMonitor`/`globalShortcut` before `ready`.** They throw or no-op; gate behind `app.whenReady()`. `screen` cannot even be `require`d meaningfully before ready in some flows.
- **Passing untrusted input to `shell.openExternal`.** It can launch arbitrary protocols; validate the URL (allow only `https:`/`mailto:`) before opening.
- **Confusing `trashItem` with delete.** `trashItem` moves to the OS trash and is recoverable; it is not `fs.unlink`.
- **Assuming `globalShortcut.register` succeeded.** Check the returned `boolean`; Media keys on macOS need accessibility permission.
- **Feeding `decryptString` a raw/utf-8 string.** It must receive the exact `Buffer` from `encryptString`; store the buffer, not a re-encoded string. Always check `isEncryptionAvailable()` first.
- **Forgetting `unregisterAll()`.** Leaked global shortcuts persist for the process lifetime.
- **Calling `clipboard`/`safeStorage` from the renderer.** These are main-process APIs — bridge them via IPC + a `contextBridge` preload.

## Reference
Full API tables: [reference.md](reference.md)
