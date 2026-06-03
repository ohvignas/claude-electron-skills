# OS Integration — API reference (Electron 42)

Source: https://www.electronjs.org/docs/latest/api/shell, https://www.electronjs.org/docs/latest/api/clipboard, https://www.electronjs.org/docs/latest/api/global-shortcut, https://www.electronjs.org/docs/latest/api/power-monitor, https://www.electronjs.org/docs/latest/api/power-save-blocker, https://www.electronjs.org/docs/latest/api/screen, https://www.electronjs.org/docs/latest/api/structures/display, https://www.electronjs.org/docs/latest/api/system-preferences, https://www.electronjs.org/docs/latest/api/desktop-capturer, https://www.electronjs.org/docs/latest/api/safe-storage — pinned to Electron 42.

Platform tags: **(mac)** macOS-only, **(win)** Windows-only, **(linux)** Linux-only. Unmarked = all platforms. Unless noted, every module here is **main-process only**; bridge to renderers via IPC.

---

## Module: `shell`

| Signature | Returns | Notes |
|---|---|---|
| `shell.showItemInFolder(fullPath)` | `void` | Open the containing folder and select the file. |
| `shell.openPath(path)` | `Promise<string>` | Open with default app; resolves to `''` on success or an error message string. |
| `shell.openExternal(url[, options])` | `Promise<void>` | Open URL/protocol in the OS default handler (e.g. `https:`, `mailto:`). Max 2081 chars on Windows. **Validate untrusted URLs.** |
| `shell.trashItem(path)` | `Promise<void>` | Move file/dir to the OS trash; rejects on error. Recoverable — not a delete. |
| `shell.beep()` | `void` | Play the system beep. |
| `shell.writeShortcutLink(shortcutPath[, operation], options)` **(win)** | `boolean` | `operation`: `'create'` (default) / `'update'` / `'replace'`; `options` is `ShortcutDetails`. |
| `shell.readShortcutLink(shortcutPath)` **(win)** | `ShortcutDetails` | Throws on error. |

**`OpenExternalOptions`:** `activate` boolean *(mac, default `true`, bring app to foreground)* · `workingDirectory` string *(win)* · `logUsage` boolean *(win, default `false`)*.

**`ShortcutDetails` (win):** `target` string · `cwd` string · `args` string · `description` string · `icon` string · `iconIndex` number · `appUserModelId` string · `toastActivatorClsid` string.

---

## Module: `clipboard`

Synchronous API. Optional `type` is `'clipboard'` (default) or `'selection'` **(linux only)**.

| Signature | Returns | Notes |
|---|---|---|
| `clipboard.readText([type])` | `string` | Plain text. |
| `clipboard.writeText(text[, type])` | `void` | — |
| `clipboard.readHTML([type])` | `string` | Markup. |
| `clipboard.writeHTML(markup[, type])` | `void` | — |
| `clipboard.readImage([type])` | `NativeImage` | — |
| `clipboard.writeImage(image[, type])` | `void` | — |
| `clipboard.readRTF([type])` | `string` | — |
| `clipboard.writeRTF(text[, type])` | `void` | — |
| `clipboard.readBookmark()` **(mac/win)** | `{ title: string, url: string }` | `title` is empty on Windows. |
| `clipboard.writeBookmark(title, url[, type])` **(mac/win)** | `void` | `title` unused on Windows. |
| `clipboard.readFindText()` **(mac)** | `string` | The find pasteboard text. |
| `clipboard.writeFindText(text)` **(mac)** | `void` | — |
| `clipboard.clear([type])` | `void` | — |
| `clipboard.availableFormats([type])` | `string[]` | Supported format types currently on the clipboard. |
| `clipboard.has(format[, type])` *(Experimental)* | `boolean` | — |
| `clipboard.read(format)` *(Experimental)* | `string` | `format` must be ASCII with a `/` separator. |
| `clipboard.readBuffer(format)` *(Experimental)* | `Buffer` | — |
| `clipboard.writeBuffer(format, buffer[, type])` *(Experimental)* | `void` | — |
| `clipboard.write(data[, type])` | `void` | Write several formats atomically. |

**`write(data)` object:** `text` string · `html` string · `image` `NativeImage` · `rtf` string · `bookmark` string *(title of the `text` URL, mac/win)*.

---

## Module: `globalShortcut`

Cannot be used **before the `app` `ready` event**. `accelerator` is an [`Accelerator`](https://www.electronjs.org/docs/latest/api/accelerator) string, e.g. `'CommandOrControl+Shift+K'`, `'Alt+F4'`, `'MediaPlayPause'`.

| Signature | Returns | Notes |
|---|---|---|
| `globalShortcut.register(accelerator, callback)` | `boolean` | `false` if registration failed (OS/another app owns it). |
| `globalShortcut.registerAll(accelerators, callback)` | `void` | `accelerators` is `string[]`; one shared `callback`. |
| `globalShortcut.isRegistered(accelerator)` | `boolean` | Whether **this** app registered it; `false` if another app owns it. |
| `globalShortcut.unregister(accelerator)` | `void` | — |
| `globalShortcut.unregisterAll()` | `void` | Call on `app` `will-quit`. |

**macOS 10.14+ caveat:** the media accelerators `Media Play/Pause`, `Media Next Track`, `Media Previous Track`, `Media Stop` require trusted-accessibility authorization (see `systemPreferences.isTrustedAccessibilityClient`).

---

## Module: `powerMonitor`

Usable only after the `app` `ready` event. Emits via `EventEmitter`.

| Signature | Returns | Notes |
|---|---|---|
| `powerMonitor.getSystemIdleState(idleThreshold)` | `string` | `idleThreshold` in seconds → `'active'` / `'idle'` / `'locked'` / `'unknown'` (`'locked'` only where supported). |
| `powerMonitor.getSystemIdleTime()` | `Integer` | Idle time in seconds. |
| `powerMonitor.getCurrentThermalState()` **(mac)** | `string` | `'unknown'` / `'nominal'` / `'fair'` / `'serious'` / `'critical'`. |
| `powerMonitor.isOnBatteryPower()` | `boolean` | Current AC/battery state. |

**Property:** `powerMonitor.onBatteryPower` `boolean` — `true` when on battery.

### Events

| Event | Platform | Args / notes |
|---|---|---|
| `suspend` | all | System going to sleep. |
| `resume` | all | System resuming. |
| `on-ac` | mac/win | Switched to AC power. |
| `on-battery` | mac/win | Switched to battery. |
| `thermal-state-change` | mac | `details.state`: `'unknown'`/`'nominal'`/`'fair'`/`'serious'`/`'critical'`. |
| `speed-limit-change` | mac/win | `details.limit`: number (percent of CPU capacity). |
| `shutdown` | mac/linux | Supports `e.preventDefault()` to delay logout/shutdown. |
| `lock-screen` | mac/win | Screen locked. |
| `unlock-screen` | mac/win | Screen unlocked. |
| `user-did-become-active` | mac | User activity resumed. |
| `user-did-resign-active` | mac | User became inactive. |

---

## Module: `powerSaveBlocker`

| Signature | Returns | Notes |
|---|---|---|
| `powerSaveBlocker.start(type)` | `Integer` | Start a blocker; returns its id. |
| `powerSaveBlocker.stop(id)` | `boolean` | Stop the blocker with `id`. |
| `powerSaveBlocker.isStarted(id)` | `boolean` | Whether that blocker is active. |

**`type` values:** `'prevent-app-suspension'` — keep the system awake (background work, downloads, audio) but **allow the display to sleep**. `'prevent-display-sleep'` — keep system **and** screen awake (video playback). When blockers of both types are active, `prevent-display-sleep` takes precedence until it stops, then `prevent-app-suspension` applies.

---

## Module: `screen`

**Cannot be used until the `app` `ready` event is emitted** (do not `require` and call it at module top level). Implements `EventEmitter`. Coordinates are in DIP points unless noted.

| Signature | Returns | Notes |
|---|---|---|
| `screen.getCursorScreenPoint()` | `Point` | Current absolute cursor position (DIP). |
| `screen.getPrimaryDisplay()` | `Display` | The primary display. |
| `screen.getAllDisplays()` | `Display[]` | All connected displays. |
| `screen.getDisplayNearestPoint(point)` | `Display` | Display nearest the given `Point`. |
| `screen.getDisplayMatching(rect)` | `Display` | Display that most overlaps `rect` (`Rectangle`). |
| `screen.screenToDipPoint(point)` **(win/linux)** | `Point` | Physical → DIP. |
| `screen.dipToScreenPoint(point)` **(win/linux)** | `Point` | DIP → physical. |
| `screen.screenToDipRect(window, rect)` **(win/linux)** | `Rectangle` | `window`: `BrowserWindow \| null`. |
| `screen.dipToScreenRect(window, rect)` **(win/linux)** | `Rectangle` | — |

### Events

| Event | Args |
|---|---|
| `display-added` | `event`, `newDisplay` `Display` |
| `display-removed` | `event`, `oldDisplay` `Display` |
| `display-metrics-changed` | `event`, `display` `Display`, `changedMetrics` `string[]` (e.g. `'bounds'`, `'workArea'`, `'scaleFactor'`, `'rotation'`) |

### `Display` object

| Property | Type | Notes |
|---|---|---|
| `id` | `number` | Unique id; `-1` invalid/unknown, `-10` virtual unified desktop. |
| `label` | `string` | Platform-provided friendly name. |
| `rotation` | `number` | `0` / `90` / `180` / `270` (clockwise degrees). |
| `scaleFactor` | `number` | Device pixel scale factor (DPI). |
| `touchSupport` | `string` | `'available'` / `'unavailable'` / `'unknown'`. |
| `accelerometerSupport` | `string` | `'available'` / `'unavailable'` / `'unknown'`. |
| `monochrome` | `boolean` | Monochrome display. |
| `colorSpace` | `string` | Color-space representation. |
| `colorDepth` | `number` | Bits per pixel. |
| `depthPerComponent` | `number` | Bits per color component. |
| `bounds` | `Rectangle` | Display bounds in DIP. |
| `size` | `Size` | Display size. |
| `displayFrequency` | `number` | Refresh rate. |
| `workArea` | `Rectangle` | Usable area (excludes taskbar/dock), DIP. |
| `workAreaSize` | `Size` | Usable area size. |
| `internal` | `boolean` | `true` if internal (built-in) display. |
| `detected` | `boolean` | `true` if the OS detects the display. |
| `maximumCursorSize` | `Size` | Max cursor size in native pixels. |
| `nativeOrigin` | `Point` | Origin in native pixel coords (X11-like only). |

---

## Module: `systemPreferences`

Mostly **(mac/win)**. Reads native theme, colors, and media permissions.

### Color & appearance

| Signature | Returns | Notes |
|---|---|---|
| `systemPreferences.getAccentColor()` | `string` | System-wide accent color as RGBA hex. |
| `systemPreferences.getColor(color)` **(mac/win)** | `string` | `#RRGGBBAA`. Windows keys e.g. `window`, `menu`, `button-text`, `desktop`, `active-border`; macOS keys e.g. `control`, `label`, `link`, `separator`, `window-background`. Throws on invalid key. |
| `systemPreferences.getSystemColor(color)` **(mac)** | `string` | `blue`/`brown`/`gray`/`green`/`orange`/`pink`/`purple`/`red`/`yellow`. |
| `systemPreferences.getEffectiveAppearance()` **(mac)** | `string` | `'dark'` / `'light'` / `'unknown'`. |
| `systemPreferences.getAnimationSettings()` | `Object` | `{ shouldRenderRichAnimation, scrollAnimationsEnabledBySystem, prefersReducedMotion }`. |

### Media access

| Signature | Returns | Notes |
|---|---|---|
| `systemPreferences.getMediaAccessStatus(mediaType)` **(mac/win)** | `string` | `mediaType`: `'microphone'`/`'camera'`/`'screen'` → `'not-determined'`/`'granted'`/`'denied'`/`'restricted'`/`'unknown'`. |
| `systemPreferences.askForMediaAccess(mediaType)` **(mac)** | `Promise<boolean>` | `'microphone'` or `'camera'`; needs `NSMicrophoneUsageDescription` / `NSCameraUsageDescription` in Info.plist. |

### User defaults (mac)

| Signature | Returns | Notes |
|---|---|---|
| `systemPreferences.getUserDefault(key, type)` | `UserDefaultTypes[Type]` | `type`: `'string'`/`'boolean'`/`'integer'`/`'float'`/`'double'`/`'url'`/`'array'`/`'dictionary'`. |
| `systemPreferences.setUserDefault(key, type, value)` | `void` | — |
| `systemPreferences.registerDefaults(defaults)` | `void` | — |
| `systemPreferences.removeUserDefault(key)` | `void` | — |

### Notifications (mac)

| Signature | Returns | Notes |
|---|---|---|
| `systemPreferences.subscribeNotification(event, callback)` | `number` | `event` `string \| null`; callback `(event, userInfo, object)`. Returns a subscriber id. |
| `systemPreferences.unsubscribeNotification(id)` | `void` | — |
| `systemPreferences.subscribeLocalNotification(event, callback)` | `number` | `NSNotificationCenter`. |
| `systemPreferences.subscribeWorkspaceNotification(event, callback)` | `number` | `NSWorkspace` notification center. |
| `systemPreferences.postNotification(event, userInfo[, deliverImmediately])` | `void` | Also `postLocalNotification`, `postWorkspaceNotification`. |

### Touch ID & accessibility (mac)

| Signature | Returns | Notes |
|---|---|---|
| `systemPreferences.canPromptTouchID()` | `boolean` | — |
| `systemPreferences.promptTouchID(reason)` | `Promise<void>` | Resolves on success. |
| `systemPreferences.isTrustedAccessibilityClient(prompt)` | `boolean` | `prompt` shows the accessibility request dialog. |
| `systemPreferences.isSwipeTrackingFromScrollEventsEnabled()` | `boolean` | — |

### Properties & events

| Member | Notes |
|---|---|
| `systemPreferences.effectiveAppearance` **(mac, readonly)** | `'dark'`/`'light'`/`'unknown'`. |
| `accessibilityDisplayShouldReduceTransparency` **(mac, deprecated)** | Use `nativeTheme.prefersReducedTransparency`. |
| event `accent-color-changed` **(win/linux)** | `event`, `newColor` `string` (RGBA hex). |
| event `color-changed` **(win)** | `event`. |

---

## Module: `desktopCapturer`

Main process. Used to enumerate screen/window capture sources for `getDisplayMedia`.

| Signature | Returns | Notes |
|---|---|---|
| `desktopCapturer.getSources(options)` | `Promise<DesktopCapturerSource[]>` | Enumerate sources. |

**`options`:** `types` `string[]` — any of `'screen'`, `'window'` · `thumbnailSize` `Size` (default `150×150`; set `width/height` `0` to skip thumbnails) · `fetchWindowIcons` boolean (default `false`).

**`DesktopCapturerSource`:** `id` string · `name` string · `display_id` string · `thumbnail` `NativeImage` · `appIcon` `NativeImage` (`null` for screens or when `fetchWindowIcons` is `false`).

**Integration:** in main, set `session.defaultSession.setDisplayMediaRequestHandler((request, callback) => { ... callback({ video: source }) })` and call `desktopCapturer.getSources(...)` inside it; the renderer then calls `navigator.mediaDevices.getDisplayMedia()`. Per the web standard, `getDisplayMedia` does **not** allow `deviceId` source selection — the older `getUserMedia` with `chromeMediaSource: 'desktop'` constraints is the legacy path.

---

## Module: `safeStorage`

OS-keychain string encryption. Encryption is **not available until the `app` `ready` event** (Windows/Linux); macOS requires Keychain access.

| Signature | Returns | Notes |
|---|---|---|
| `safeStorage.isEncryptionAvailable()` | `boolean` | Check before encrypting. On Linux, `true` only after `ready` with an accessible secret store. |
| `safeStorage.isAsyncEncryptionAvailable()` | `Promise<boolean>` | Whether async ops are available. |
| `safeStorage.encryptString(plainText)` | `Buffer` | Throws if unavailable. **Persist this Buffer.** |
| `safeStorage.decryptString(encrypted)` | `string` | `encrypted` **must** be a Buffer from `encryptString`. |
| `safeStorage.encryptStringAsync(plainText)` | `Promise<Buffer>` | Non-blocking; supports key rotation. |
| `safeStorage.decryptStringAsync(encrypted)` | `Promise<{ shouldReEncrypt: boolean, result: string }>` | `shouldReEncrypt` signals key rotation. |
| `safeStorage.setUsePlainTextEncryption(usePlainText)` **(linux)** | `void` | Force in-memory password when no OS store exists; no-op on win/mac. |
| `safeStorage.getSelectedStorageBackend()` **(linux)** | `string` | `'basic_text'` / `'gnome_libsecret'` / `'kwallet'` / `'kwallet5'` / `'kwallet6'` / `'unknown'` (before `ready`). |

**Backends:** macOS = **Keychain** (protects from other users and other apps); Windows = **DPAPI** (protects from other users, **not** same-userspace apps); Linux = `kwallet*` / `gnome-libsecret` / Portal Secret. With the `basic_text` backend the data is encrypted with a hardcoded plaintext password — **no real protection.**
