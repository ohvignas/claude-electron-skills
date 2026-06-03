# WebContents & Navigation — API reference (Electron 42)

Source: https://www.electronjs.org/docs/latest/api/web-contents, /api/web-frame, /api/web-frame-main, /api/webview-tag, /api/window-open — pinned to Electron 42 (v42.3.2).

## `webContents`

Renders and controls web content. Lives on `BrowserWindow.webContents`, `WebContentsView.webContents`, `<webview>`, and `app.on('web-contents-created', (e, contents) => …)`.

### Headline instance methods
| Method | Returns | Notes |
|---|---|---|
| `contents.loadURL(url[, options])` | `Promise<void>` | `options`: `httpReferrer`, `userAgent`, `extraHeaders`, `postData`, `baseURLForDataURL`. Resolves when loaded, rejects on failure. |
| `contents.loadFile(filePath[, options])` | `Promise<void>` | `options`: `query`, `search`, `hash`. Path relative to app root. |
| `contents.downloadURL(url[, options])` | `void` | Triggers a download; observe via `session.on('will-download')`. |
| `contents.getURL()` | `string` | Current page URL. |
| `contents.getTitle()` | `string` | Current page title. |
| `contents.executeJavaScript(code[, userGesture])` | `Promise<any>` | Resolves with the result of the last expression; rejects if it throws. `userGesture` unlocks gated APIs. |
| `contents.executeJavaScriptInIsolatedWorld(worldId, scripts[, userGesture])` | `Promise<any>` | `scripts`: `WebSource[]`. `worldId` `0`=main, `999`=contextIsolation world, `1000+` custom. |
| `contents.send(channel, …args)` | `void` | Async IPC to this page's renderer; received by `ipcRenderer.on`. Args must be Structured-Clone-able. |
| `contents.sendToFrame(frameId, channel, …args)` | `void` | `frameId`: `Integer` or `[processId, frameId]` for sub-frames. |
| `contents.postMessage(channel, message, [transfer])` | `void` | `transfer`: `MessagePortMain[]` handed to the renderer (read on `e.ports`). |
| `contents.setWindowOpenHandler(handler)` | `void` | `handler(details) => WindowOpenHandlerResponse`. Runs in main; **deny by default**. |
| `contents.openDevTools([options])` | `void` | `options.mode`: `'left'\|'right'\|'bottom'\|'undocked'\|'detach'`; `options.activate`. |
| `contents.closeDevTools()` | `void` | — |
| `contents.isDevToolsOpened()` | `boolean` | — |
| `contents.print([options][, callback])` | `void` | `callback(success, failureReason)`. `options`: `silent`, `printBackground`, `deviceName`, `pageSize`, … |
| `contents.printToPDF(options)` | `Promise<Buffer>` | `options`: `landscape`, `printBackground`, `pageSize`, `margins`, `scale`, `pageRanges`, … |
| `contents.capturePage([rect][, opts])` | `Promise<NativeImage>` | `rect` (`Rectangle`) limits the area; `opts`: `stayHidden`, `stayAwake`. |
| `contents.setZoomFactor(factor)` | `void` | `factor` = percent/100 (`3.0` = 300%). Must be `> 0`. |
| `contents.getZoomFactor()` | `number` | — |
| `contents.setZoomLevel(level)` | `void` | `0` = default; each step ≈ ±20%. |
| `contents.getZoomLevel()` | `number` | — |
| `contents.insertCSS(css[, options])` | `Promise<string>` | Returns a key; remove with `removeInsertedCSS(key)`. `options.cssOrigin`: `'user'\|'author'`. |
| `contents.reload()` / `reloadIgnoringCache()` | `void` | Reload (with / without cache). |
| `contents.stop()` | `void` | Stop pending navigation. |
| `contents.canGoBack()` / `canGoForward()` | `boolean` | History availability. |
| `contents.goBack()` / `goForward()` | `void` | Navigate history. |
| `contents.focus()` | `void` | Focus the page. |
| `contents.isLoading()` | `boolean` | A resource is loading. |
| `contents.isCrashed()` | `boolean` | Renderer crashed. |
| `contents.setAudioMuted(muted)` | `void` | Mute/unmute the page. |
| `contents.setUserAgent(userAgent)` | `void` | Override the UA string. |

### Navigation lifecycle events
Order for a typical top-level load: `did-start-navigation` → (`will-redirect`/`did-redirect-navigation`)* → `did-navigate` → `dom-ready` → `did-finish-load` (or `did-fail-load`). `will-navigate`/`will-frame-navigate` fire **before** and are **cancelable** via `details.preventDefault()`.

| Event | Arguments | Notes |
|---|---|---|
| `'will-navigate'` | `(details)` | **Main frame only.** `details` is the `Event`: `{ url, isSameDocument, isMainFrame, frame, initiator }`. `details.preventDefault()` blocks it. (Legacy positional args `(event, url, isInPlace, isMainFrame, frameProcessId, frameRoutingId)` still passed.) |
| `'will-frame-navigate'` | `(details)` | Like `will-navigate` but for **any** frame (incl. iframes). Cancelable. |
| `'did-start-navigation'` | `(details)` | `details` is the `Event`: `{ url, isSameDocument, isMainFrame, frame, initiator }`. |
| `'will-redirect'` | `(details)` | A server redirect is about to happen. Cancelable. |
| `'did-redirect-navigation'` | `(details)` | A redirect occurred (not cancelable). |
| `'did-navigate'` | `(event, url, httpResponseCode, httpStatusText)` | Main-frame navigation committed. |
| `'did-frame-navigate'` | `(event, url, httpResponseCode, httpStatusText, isMainFrame, frameProcessId, frameRoutingId)` | Any-frame navigation committed. |
| `'did-navigate-in-page'` | `(event, url, isMainFrame, frameProcessId, frameRoutingId)` | In-page nav (`pushState`/anchor). **Not** cancelable. |
| `'did-start-loading'` | `(event)` | Spinner-start. |
| `'did-stop-loading'` | `(event)` | Spinner-stop. |
| `'did-finish-load'` | `(event)` | `onload` fired, page fully loaded. |
| `'did-fail-load'` | `(event, errorCode, errorDescription, validatedURL, isMainFrame, frameProcessId, frameRoutingId)` | Load failed. `errorCode` is a Chromium net error (e.g. `-106` `ERR_INTERNET_DISCONNECTED`, `-3` aborted). |
| `'did-fail-provisional-load'` | `(event, errorCode, errorDescription, validatedURL, isMainFrame, frameProcessId, frameRoutingId)` | Failed before commit (e.g. cancelled). |
| `'dom-ready'` | `(event)` | DOM ready in the top frame. |
| `'page-title-updated'` | `(event, title, explicitSet)` | `explicitSet` false when derived from the URL. |
| `'render-process-gone'` | `(event, details)` | `details.reason`: `'clean-exit'\|'abnormal-exit'\|'killed'\|'crashed'\|'oom'\|'launch-failed'\|'integrity-failure'\|'memory-eviction'`. |
| `'unresponsive'` / `'responsive'` | `(event)` | Renderer hung / recovered. |
| `'did-create-window'` | `(window, details)` | After `window.open` creates a child. `details`: `{ url, frameName, options, referrer, postBody?, disposition }`. |

### `setWindowOpenHandler` — `details` & response
`details`: `{ url, frameName, features, disposition, referrer, postBody? }`. `disposition` ∈ `'default' | 'foreground-tab' | 'background-tab' | 'new-window' | 'other'`.

Return a `WindowOpenHandlerResponse`:
- `{ action: 'deny' }` — refuse the window.
- `{ action: 'allow', overrideBrowserWindowOptions?, outlivesOpener?, createWindow? }`
  - `overrideBrowserWindowOptions`: `BrowserWindowConstructorOptions` merged over the defaults.
  - `outlivesOpener` (`boolean`, default `false`): keep the child alive after the opener closes.
  - `createWindow(options) => WebContents`: custom factory (e.g. a `WebContentsView`) instead of a `BrowserWindow`.

## `webFrame`

**Renderer-side** module (`require('electron').webFrame`). Operates on the **current** frame only.

| Member | Returns | Notes |
|---|---|---|
| `webFrame.setZoomFactor(factor)` | `void` | Percent/100; `> 0`. |
| `webFrame.getZoomFactor()` | `number` | — |
| `webFrame.setZoomLevel(level)` | `void` | ±1 ≈ ±20%; default limits 50–300%. Zoom policy is same-origin. |
| `webFrame.getZoomLevel()` | `number` | — |
| `webFrame.setVisualZoomLevelLimits(min, max)` | `void` | Pinch-to-zoom limits (disabled by default). |
| `webFrame.setSpellCheckProvider(language, provider)` | `void` | `provider.spellCheck(words, callback)` returns misspelled words. |
| `webFrame.insertCSS(css[, options])` | `string` | Returns a key for `removeInsertedCSS`. `options.cssOrigin`: `'user'\|'author'`. |
| `webFrame.insertText(text)` | `void` | Insert text into the focused element. |
| `webFrame.executeJavaScript(code[, userGesture][, callback])` | `Promise<any>` | In the current page. |
| `webFrame.executeJavaScriptInIsolatedWorld(worldId, scripts[, userGesture][, callback])` | `Promise<any>` | Won't reject on script failure. |
| `webFrame.setIsolatedWorldInfo(worldId, info)` | `void` | `info`: `{ securityOrigin, csp, name }`; origin required if `csp` set. |
| `webFrame.getResourceUsage()` | `Object` | Blink cache stats (images, scripts, cssStyleSheets, fonts, other). |
| `webFrame.clearCache()` | `void` | Frees unused memory (use sparingly — refilling caches is costly). |
| `webFrame.getFrameForSelector(selector)` | `WebFrame \| null` | Frame element matching a CSS selector. |
| `webFrame.findFrameByName(name)` | `WebFrame \| null` | Child frame by name. |
| `webFrame.findFrameByRoutingId(routingId)` | `WebFrame \| null` | **Deprecated** — use `findFrameByToken`. |

| Property (readonly) | Type | Notes |
|---|---|---|
| `webFrame.top` | `WebFrame \| null` | Top frame of the tree. |
| `webFrame.opener` | `WebFrame \| null` | Frame that opened this one. |
| `webFrame.parent` | `WebFrame \| null` | Parent frame. |
| `webFrame.firstChild` | `WebFrame \| null` | First child frame. |
| `webFrame.nextSibling` | `WebFrame \| null` | Next sibling. |
| `webFrame.routingId` | `Integer` | **Deprecated** — use `frameToken`. |

## `webFrameMain`

**Main-side** module for looking up frames across `WebContents`. `event.senderFrame` on IPC events (`ipcMain.on`/`handle`) is a `WebFrameMain` — validate `senderFrame.url`/`.origin` before privileged work.

| Static method | Returns | Notes |
|---|---|---|
| `webFrameMain.fromId(processId, routingId)` | `WebFrameMain \| undefined` | By process + routing id. |
| `webFrameMain.fromFrameToken(processId, frameToken)` | `WebFrameMain \| null` | By process id + token. |

| Instance method | Returns | Notes |
|---|---|---|
| `frame.executeJavaScript(code[, userGesture])` | `Promise<any>` | Evaluate in this frame. |
| `frame.reload()` | `boolean` | `true` on success. |
| `frame.isDestroyed()` | `boolean` | — |
| `frame.send(channel, …args)` | `void` | Async IPC to this frame's renderer. |
| `frame.postMessage(channel, message, [transfer])` | `void` | `transfer`: `MessagePortMain[]`. |
| `frame.collectJavaScriptCallStack()` | `Promise<string \| undefined>` | Experimental. |

| Instance property (readonly) | Type | Notes |
|---|---|---|
| `frame.ipc` | `IpcMain` | Frame-scoped IPC. |
| `frame.url` | `string` | Current URL. |
| `frame.origin` | `string` | RFC 6454 serialized origin. |
| `frame.top` / `parent` | `WebFrameMain \| null` | Top / parent frame. |
| `frame.frames` | `WebFrameMain[]` | Direct children. |
| `frame.framesInSubtree` | `WebFrameMain[]` | Whole subtree incl. self. |
| `frame.frameTreeNodeId` | `Integer` | Browser-global frame id. |
| `frame.name` | `string` | Frame name. |
| `frame.frameToken` | `string` | Unique token. |
| `frame.processId` / `osProcessId` / `routingId` | `Integer` | Chromium / OS / routing ids. |
| `frame.visibilityState` | `string` | Document visibility. |
| `frame.detached` | `boolean` | Detached from the tree. |

| Instance event | Notes |
|---|---|
| `'dom-ready'` | Document loaded in the frame. |

## `<webview>` tag

> **Discouraged.** The docs state: *"We currently recommend to not use the webview tag"* — it's based on Chromium's webview, whose architecture is in flux (rendering/navigation/event-routing instability). **Prefer `WebContentsView`** (or an `iframe`). Disabled by default since Electron 5 — set `webPreferences: { webviewTag: true }` to enable.

### Key attributes
| Attribute | Purpose |
|---|---|
| `src` | Visible URL; setting it starts a top-level navigation. |
| `nodeintegration` | Grant Node (`require`, `process`) to the guest (insecure). |
| `nodeintegrationinsubframes` | Experimental Node in nested iframes. |
| `plugins` | Allow browser plugins. |
| `preload` | Script loaded before guest scripts (`file://` URL). |
| `httpreferrer` / `useragent` | Set referrer / UA before navigation. |
| `disablewebsecurity` | Disable same-origin policy (only before first nav). |
| `partition` | Session isolation; `persist:` prefix = on-disk session. |
| `allowpopups` | Permit `window.open` from the guest. |
| `webpreferences` | Comma-separated `webPreferences` overrides. |
| `enableblinkfeatures` / `disableblinkfeatures` | Toggle Blink features. |

### Key methods
| Method | Returns | Notes |
|---|---|---|
| `<webview>.loadURL(url[, options])` | `Promise<void>` | — |
| `<webview>.getURL()` / `getTitle()` | `string` | — |
| `<webview>.isLoading()` | `boolean` | — |
| `<webview>.reload()` / `stop()` | `void` | — |
| `<webview>.goBack()` / `goForward()` | `void` | — |
| `<webview>.canGoBack()` / `canGoForward()` | `boolean` | — |
| `<webview>.executeJavaScript(code[, userGesture])` | `Promise<any>` | — |
| `<webview>.insertCSS(css)` | `Promise<string>` | Returns a key. |
| `<webview>.openDevTools()` | `void` | — |
| `<webview>.send(channel, …args)` / `sendToFrame(frameId, channel, …args)` | `Promise<void>` | IPC to the guest; guest replies via `ipcRenderer.sendToHost`. |
| `<webview>.printToPDF(options)` | `Promise<Uint8Array>` | — |
| `<webview>.capturePage([rect])` | `Promise<NativeImage>` | — |
| `<webview>.setZoomFactor(factor)` | `void` | — |
| `<webview>.getWebContentsId()` | `Number` | Id for `webContents.fromId(...)` lookups in main. |

### Key DOM events
`load-commit`, `did-start-loading`, `did-stop-loading`, `did-finish-load`, `did-fail-load`, `dom-ready`, `did-navigate`, `did-navigate-in-page`, `will-navigate`, `page-title-updated`, `page-favicon-updated`, `console-message`, `ipc-message`, `context-menu`, `found-in-page`, `render-process-gone`, `media-started-playing`, `media-paused`, `did-attach`, `destroyed`.

## `window.open` features (renderer)

`window.open(url[, frameName][, features])` returns a `Window` proxy; Electron backs it with a `BrowserWindow`. `features` is a comma-separated list; a parsed subset maps to window options:

| Feature | Maps to |
|---|---|
| `width`, `height`, `x`/`left`, `y`/`top` | `BrowserWindow` geometry. |
| `show`, `frame`, `title`, `backgroundColor` | `BrowserWindow` options. |
| `zoomFactor`, `nodeIntegration`, `javascript`, `contextIsolation`, `webviewTag` | `webPreferences` (un-nested in the string). |

Inheritance from the opener: child has `nodeIntegration` off if the parent does; `contextIsolation` on if the parent has it; `javascript` off if the parent has it. Privileged/filesystem features (e.g. `icon`) are ignored from the renderer. The main-process `setWindowOpenHandler` always has final say over what is actually created.
