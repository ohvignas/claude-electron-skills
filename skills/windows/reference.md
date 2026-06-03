# Windows & Views — API reference (Electron 42)

Source: https://www.electronjs.org/docs/latest/api/browser-window, https://www.electronjs.org/docs/latest/api/base-window, https://www.electronjs.org/docs/latest/api/web-contents-view, https://www.electronjs.org/docs/latest/api/browser-view, https://www.electronjs.org/docs/latest/api/view — pinned to Electron 42.

Platform tags: **(mac)** macOS-only, **(win)** Windows-only, **(linux)** Linux-only. Unmarked = all platforms.

Class hierarchy: `BrowserWindow extends BaseWindow` · `WebContentsView extends View` · `BrowserView` (deprecated, standalone).

---

## Module: `BrowserWindow`

`new BrowserWindow([options])` — creates a window with a single, full-size web view. Inherits all `BaseWindow` methods/events (below) plus the `webContents`.

### Constructor options (key — superset of `BaseWindowConstructorOptions`)

| Option | Type | Notes |
|---|---|---|
| `width` / `height` | `Integer` | Content+chrome unless `useContentSize`. Defaults `800`×`600`. |
| `x` / `y` | `Integer` | Position; omit to let OS place. Both required together. |
| `useContentSize` | `boolean` | `width`/`height` refer to the web page (no chrome). |
| `center` | `boolean` | Center on screen. |
| `minWidth`/`minHeight`/`maxWidth`/`maxHeight` | `Integer` | Size constraints. |
| `resizable`/`movable`/`minimizable`/`maximizable`/`closable`/`focusable` | `boolean` | User interactions. |
| `alwaysOnTop` | `boolean` | Stay above other windows. |
| `fullscreen` / `fullscreenable` | `boolean` | Start fullscreen / allow fullscreen. |
| `skipTaskbar` | `boolean` | Hide from taskbar/dock **(win/linux)**. |
| `frame` | `boolean` | `false` = frameless. |
| `parent` | `BrowserWindow \| null` | Parent for child windows. |
| `modal` | `boolean` | Modal — **requires** `parent`. |
| `show` | `boolean` | Default `true`; set `false` for the flicker-free pattern. |
| `paintWhenInitiallyHidden` | `boolean` | Render even while hidden (default `true`). |
| `backgroundColor` | `string` | Hex/RGB(A)/HSL(A)/named CSS; set to avoid white flash. |
| `transparent` | `boolean` | Transparent bg (default `false`). On **(win)** needs a frameless window. |
| `hasShadow` | `boolean` | Window shadow (default `true`). |
| `opacity` | `number` | `0.0`–`1.0` **(mac/win)**. |
| `vibrancy` | `string` | macOS blur (see `setVibrancy` values). |
| `backgroundMaterial` | `string` | **(win)** 11: `auto`/`none`/`mica`/`acrylic`/`tabbed`. |
| `roundedCorners` | `boolean` | **(mac/win)** rounded corners (default `true`; Windows needs build 22000+). |
| `titleBarStyle` | `string` | `default`, `hidden`, `hiddenInset` **(mac)**, `customButtonsOnHover` **(mac)**. |
| `titleBarOverlay` | `boolean \| object` | Window Controls Overlay **(win/linux)**: `{ color, symbolColor, height }`. |
| `trafficLightPosition` | `Point` | **(mac)** custom traffic-light offset. |
| `type` | `string` | **(linux)** `desktop`/`dock`/`toolbar`/`splash`/`notification`; **(mac)** `desktop`/`panel`; **(win)** `toolbar`. |
| `autoHideMenuBar` | `boolean` | Hide menu bar until `Alt` **(win/linux)**. |
| `kiosk` | `boolean` | Kiosk mode. |
| `webPreferences` | `object` | Web-content settings (see below). |

### `webPreferences` (commonly used)

| Key | Type | Notes |
|---|---|---|
| `preload` | `string` | Absolute path to preload script. |
| `contextIsolation` | `boolean` | Default `true` (≥12). |
| `nodeIntegration` | `boolean` | Default `false`. |
| `sandbox` | `boolean` | Default `true` (≥20). |
| `webSecurity` | `boolean` | Same-origin policy; keep `true`. |
| `session` / `partition` | `Session` / `string` | Session for this window. |
| `devTools`, `javascript`, `images`, `webgl`, `spellcheck`, `webviewTag` | `boolean` | Feature toggles. |
| `defaultFontFamily`, `defaultFontSize`, `zoomFactor` | `object`/`Integer`/`number` | Typography/zoom. |

### Content loading

| Signature | Returns | Notes |
|---|---|---|
| `win.loadURL(url[, options])` | `Promise<void>` | `options`: `httpReferrer`, `userAgent`, `extraHeaders`, `postData`, `baseURLForDataURL`. |
| `win.loadFile(filePath[, options])` | `Promise<void>` | `options`: `query` (`Record<string,string>`), `search`, `hash`. |
| `win.reload()` | `void` | Reload current page. |

### Instance methods (selected — see `BaseWindow` for shared methods)

| Signature | Returns | Notes |
|---|---|---|
| `win.setProgressBar(progress[, options])` | `void` | `progress` `0`–`1.0` (`<0` clears). `options.mode` **(win)**: `none`/`normal`/`indeterminate`/`error`/`paused`. |
| `win.setRepresentedFilename(path)` | `void` | **(mac)** proxy-icon file. |
| `win.setDocumentEdited(edited)` | `void` | **(mac)** dot in close button. |
| `win.flashFrame(flag)` | `void` | **(win/linux)** flash taskbar to get attention. |
| `win.capturePage([rect, opts])` | `Promise<NativeImage>` | Snapshot the page. |
| `win.setVibrancy(type)` | `void` | **(mac)** see values below; `null` removes. |
| `win.setBackgroundMaterial(material)` | `void` | **(win)** 11 22H2+: `auto`/`none`/`mica`/`acrylic`/`tabbed`. |
| `win.setTitleBarOverlay(options)` | `void` | **(win/linux)** `{ color, symbolColor, height }`. |
| `win.setContentProtection(enable)` | `void` | **(mac/win)** block screen capture. |

`setVibrancy` types **(mac)**: `titlebar`, `selection`, `menu`, `popover`, `sidebar`, `header`, `sheet`, `window`, `hud`, `fullscreen-ui`, `tooltip`, `content`, `under-window`, `under-page`.

### Property

| Property | Type | Notes |
|---|---|---|
| `win.webContents` | `WebContents` (readonly) | The page's content/events controller. |
| `win.id` | `Integer` (readonly) | Unique window id. |

### Events (additional to `BaseWindow`)

| Event | Notes |
|---|---|
| `'ready-to-show'` | Page rendered while hidden; show now without a flash. |
| `'page-title-updated'` | `(event, title, explicitSet)` — document title changed. |
| `'unresponsive'` / `'responsive'` | Renderer hung / recovered. |
| `'session-end'` / `'query-session-end'` | **(win)** OS shutdown/log-off. |

---

## Module: `BaseWindow`

`new BaseWindow([options])` — a native window with **no** built-in web view. Compose content via `win.contentView`. `BrowserWindow` inherits from it.

### Constructor options
Shares the windowing options with `BrowserWindow` above (sizing, `frame`, `transparent`, `parent`, `modal`, `show`, `titleBarStyle`, `vibrancy`, `backgroundMaterial`, etc.) **minus** `webPreferences` and content-loading concepts. Adds: `title` (default `"Electron"`), `icon`, `tabbingIdentifier` **(mac)**.

### Content view (composition)

| Member | Type / Signature | Notes |
|---|---|---|
| `win.contentView` | `View` | Root view; add children to it. |
| `win.contentView.addChildView(view[, index])` | `void` | Mount a `View`/`WebContentsView`. |
| `win.contentView.removeChildView(view)` | `void` | Unmount a child view. |
| `win.setContentView(view)` | `void` | Replace the root view. |
| `win.getContentView()` | `View` | Current root view. |

> Closing a `BaseWindow` does **not** destroy a child `WebContentsView`'s `webContents` — call `view.webContents.close()` manually.

### Instance methods (shared by `BrowserWindow`)

| Signature | Returns | Notes |
|---|---|---|
| `win.show()` / `win.showInactive()` | `void` | Show (and focus / without focus). |
| `win.hide()` / `win.isVisible()` | `void` / `boolean` | |
| `win.close()` / `win.destroy()` | `void` | Graceful (emits `close`) / forced. |
| `win.focus()` / `win.blur()` / `win.isFocused()` | `void`/`void`/`boolean` | |
| `win.maximize()` / `win.unmaximize()` / `win.isMaximized()` | | |
| `win.minimize()` / `win.restore()` / `win.isMinimized()` | | |
| `win.setBounds(bounds[, animate])` / `win.getBounds()` | `void` / `Rectangle` | Move+resize together. |
| `win.setSize(w, h[, animate])` / `win.getSize()` | `void` / `Integer[]` | |
| `win.setPosition(x, y[, animate])` / `win.getPosition()` | `void` / `Integer[]` | |
| `win.center()` | `void` | |
| `win.setMinimumSize(w,h)` / `win.setMaximumSize(w,h)` | `void` | |
| `win.setAspectRatio(ratio[, extraSize])` | `void` | Lock aspect ratio. |
| `win.setResizable(flag)` / `win.isResizable()` | | |
| `win.setMovable(flag)` **(mac/win)** | | |
| `win.setClosable(flag)` **(mac/win)** | | |
| `win.setAlwaysOnTop(flag[, level][, relativeLevel])` | `void` | Levels: `normal`, `floating`, `torn-off-menu`, `modal-panel`, `main-menu`, `status`, `pop-up-menu`, `screen-saver`. |
| `win.setFullScreen(flag)` / `win.isFullScreen()` | | |
| `win.setTitle(title)` / `win.getTitle()` | | |
| `win.setIcon(icon)` **(win/linux)** | `void` | |
| `win.setBackgroundColor(color)` / `win.getBackgroundColor()` | `void` / `string` | |
| `win.setOpacity(opacity)` / `win.getOpacity()` **(mac/win)** | | `0.0`–`1.0`. |
| `win.setParentWindow(parent)` / `win.getParentWindow()` | | |
| `win.getChildWindows()` | `BaseWindow[]` | |
| `win.setIgnoreMouseEvents(ignore[, options])` | `void` | Click-through. |

### Events

| Event | Notes |
|---|---|
| `'close'` | Preventable — `event.preventDefault()` to cancel. |
| `'closed'` | After close; deref the window. |
| `'focus'` / `'blur'` | |
| `'show'` / `'hide'` | |
| `'maximize'` / `'unmaximize'` / `'minimize'` / `'restore'` | |
| `'resize'` / `'resized'` / `'will-resize'` **(mac/win)** | `will-resize` is preventable. |
| `'move'` / `'moved'` / `'will-move'` **(mac/win)** | |
| `'enter-full-screen'` / `'leave-full-screen'` | |
| `'always-on-top-changed'` | `(event, isAlwaysOnTop)`. |
| `'app-command'` **(win/linux)** | Media/back/forward keys. |
| `'swipe'` / `'rotate-gesture'` **(mac)** | Trackpad gestures. |
| `'system-context-menu'` **(win/linux)** | Right-click on title bar. |

---

## Module: `WebContentsView`

`new WebContentsView([options])` — a `View` that displays a `WebContents`. Add to a `BaseWindow` via `contentView.addChildView`. **Extends `View`.**

| Member | Type / Signature | Notes |
|---|---|---|
| `options.webPreferences` | `WebPreferences` | Web-content settings (same shape as `BrowserWindow`). |
| `options.webContents` | `WebContents` | Adopt an existing `WebContents` (may live in only one view at a time). |
| `view.webContents` | `WebContents` (readonly) | The displayed contents; e.g. `view.webContents.loadURL(...)`. |

Inherits all `View` methods/properties (`setBounds`, `getBounds`, `setBackgroundColor`, `setBorderRadius`, `setVisible`, `addChildView`, `removeChildView`, `children`). **No auto-resize** — call `setBounds` on the window's `'resize'`.

---

## Module: `BrowserView` — **DEPRECATED (since 30.0.0)**

Replaced by `WebContentsView`. `new BrowserView([options])` with `options.webPreferences`. Avoid in new code; migrate existing usage.

| Signature | Returns | Notes |
|---|---|---|
| `view.webContents` | `WebContents` (readonly) | Owned contents. |
| `view.setBounds(bounds)` | `void` | Position relative to the host window. |
| `view.getBounds()` | `Rectangle` | |
| `view.setAutoResize(options)` | `void` | `{ width, height, horizontal, vertical }` — the auto-resize that `WebContentsView` lacks. |
| `view.setBackgroundColor(color)` | `void` | Hex/RGB(A)/HSL(A)/named. |

> Migration: replace `win.setBrowserView(bv)` with `win.contentView.addChildView(new WebContentsView(...))` and drive layout with `setBounds` manually.

---

## Module: `View`

`new View()` — a basic native view; the base class of `WebContentsView`. Build view trees and mount on `BaseWindow.contentView`.

| Signature | Returns | Notes |
|---|---|---|
| `view.addChildView(view[, index])` | `void` | Add child; reorders if already present. |
| `view.removeChildView(view)` | `void` | No-op if not a child. |
| `view.setBounds(bounds[, options])` | `void` | Position/size relative to parent; optional animation. |
| `view.getBounds()` | `Rectangle` | Bounds relative to parent. |
| `view.setBackgroundColor(color)` | `void` | Hex/RGB(A)/HSL(A)/named CSS. |
| `view.setBorderRadius(radius)` | `void` | Corner radius in pixels. |
| `view.setVisible(visible)` | `void` | Show/hide the view. |

| Property | Type | Notes |
|---|---|---|
| `view.children` | `View[]` (readonly) | Child views. |

| Event | Notes |
|---|---|
| `'bounds-changed'` | Emitted when layout changes the view's bounds. |
