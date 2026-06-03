# Process Model & IPC — API reference (Electron 42)

Source: https://www.electronjs.org/docs/latest/tutorial/process-model, /tutorial/context-isolation, /tutorial/ipc, /tutorial/sandbox, /tutorial/message-ports, /docs/latest/api/ipc-main, /api/ipc-renderer, /api/context-bridge, /api/message-channel-main, /api/message-port-main, /api/web-frame-main, /api/structures/ipc-main-event, /api/structures/ipc-main-invoke-event, /api/structures/ipc-renderer-event — pinned to Electron 42 (v42.3.2).

## Process model (concepts)

| Process | Runtime | Owns | Can it `require` Node? |
|---|---|---|---|
| **main** | Node.js | `app`, `BrowserWindow`, `webContents`, native modules, lifecycle | Yes |
| **renderer** | Chromium (Blink) | DOM/web standards only | No (sandboxed by default since Electron 20) |
| **preload** | renderer ctx, pre-load | bridges via `contextBridge`; sandboxed subset of Node | Polyfilled subset only |
| **utility** | Node.js (`UtilityProcess`) | untrusted/CPU-heavy/crash-prone services; `MessagePort` to renderers | Yes |

- `contextIsolation` is **on by default since Electron 12**: preload's `window` is a different object than the page's. `window.x = …` in preload is **not** visible to the page — use `contextBridge`.
- Sandboxed preload may `require()`: electron `ipcRenderer`, `contextBridge`, `crashReporter`, `nativeImage`, `webFrame`, `webUtils`; node `events`, `timers`, `url`; globals `Buffer`, `process`, `setImmediate`, `clearImmediate`.
- Disable sandbox: `webPreferences: { sandbox: false }` (per-window), `app.enableSandbox()` (global, before `ready`), or `--no-sandbox` (Chromium-wide; testing only).

## `ipcMain`

Listens in the **main** process. Module of `electron/main`. Cannot `send` — replies happen via the event object.

| Method | Returns | Notes |
|---|---|---|
| `ipcMain.on(channel, listener)` | `void` | `listener(event: IpcMainEvent, …args)`. Pairs with `ipcRenderer.send`/`sendSync`. |
| `ipcMain.once(channel, listener)` | `void` | One-shot `on`. |
| `ipcMain.off(channel, listener)` | `void` | Alias `removeListener`. |
| `ipcMain.addListener(channel, listener)` | `void` | Alias of `on`. |
| `ipcMain.removeAllListeners([channel])` | `void` | All channels if omitted. |
| `ipcMain.handle(channel, listener)` | `void` | `listener(event: IpcMainInvokeEvent, …args) => Promise<any> \| any`. Pairs with `ipcRenderer.invoke`. Return value/Promise is sent back. |
| `ipcMain.handleOnce(channel, listener)` | `void` | One-shot `handle`. |
| `ipcMain.removeHandler(channel)` | `void` | Removes the `handle`/`handleOnce` handler. |

### `IpcMainEvent` (passed to `on`/`once`)
| Property | Type | Notes |
|---|---|---|
| `type` | `String` | e.g. `frame`. |
| `processId` | `Integer` | Internal id of the sending renderer process. |
| `frameId` | `Integer` | Id of the sending frame. |
| `returnValue` | `any` | Set to reply to a synchronous (`sendSync`) message. |
| `sender` | `WebContents` | The `webContents` that sent the message. |
| `senderFrame` | `WebFrameMain \| null` | Readonly; `null` if the frame navigated/was destroyed. **Validate this before privileged work.** |
| `ports` | `MessagePortMain[]` | Ports transferred with the message (from `postMessage`). |
| `reply(channel, …args)` | method | Sends an IPC message back to the frame that sent the original. |

### `IpcMainInvokeEvent` (passed to `handle`/`handleOnce`)
Has `type`, `processId`, `frameId`, `sender` (`WebContents`), `senderFrame` (`WebFrameMain \| null`). **No `reply`, no `returnValue`** — return a value/Promise from the handler instead.

## `ipcRenderer`

Used in the **renderer**/preload. Module of `electron/renderer`. Never expose the whole object to the page.

| Method | Returns | Notes |
|---|---|---|
| `ipcRenderer.send(channel, …args)` | `void` | Async fire-and-forget to main; handled by `ipcMain.on`. |
| `ipcRenderer.invoke(channel, …args)` | `Promise<any>` | Two-way; resolves with `ipcMain.handle`'s return. **Preferred** over send/reply. |
| `ipcRenderer.sendSync(channel, …args)` | `any` | **Blocks** the renderer; main replies via `event.returnValue`. Avoid. |
| `ipcRenderer.postMessage(channel, message, [transfer])` | `void` | `transfer`: `MessagePort[]` whose ownership moves to main. |
| `ipcRenderer.sendToHost(channel, …args)` | `void` | Like `send` but targets the host page of a `<webview>`. |
| `ipcRenderer.on(channel, listener)` | `void` | `listener(event: IpcRendererEvent, …args)`. Pairs with `webContents.send`. |
| `ipcRenderer.once(channel, listener)` | `void` | One-shot `on`. |
| `ipcRenderer.off(channel, listener)` | `void` | Alias `removeListener` (v28+). |
| `ipcRenderer.addListener(channel, listener)` | `void` | Alias of `on`. |
| `ipcRenderer.removeAllListeners([channel])` | `void` | All channels if omitted. |

### `IpcRendererEvent` (passed to `on`/`once`)
| Property | Type | Notes |
|---|---|---|
| `sender` | `IpcRenderer` | The `IpcRenderer` that emitted the event. |
| `ports` | `MessagePort[]` | Ports transferred with the message. |

## `contextBridge`

Runs in **preload**. Safely exposes APIs across the `contextIsolation` boundary.

| Method | Notes |
|---|---|
| `contextBridge.exposeInMainWorld(apiKey, api)` | Injects `api` at `window[apiKey]` in the page's main world. |
| `contextBridge.exposeInIsolatedWorld(worldId, apiKey, api)` | `worldId` Integer: `0` = default world, `999` = contextIsolation world; use `1000+` for custom. |

**What crosses the bridge (Structured-Clone-like).** Copied & frozen: `string`, `number`, `boolean`, `Object` (string keys), `Array`, `Error`, `Blob`, `VideoFrame`, other cloneable types. `Promise`: supported. `Function`: proxied to the other context — prototypes dropped, **classes/constructors don't work**. Updates on one side **don't propagate** to the other.
**Not supported:** `Symbol`, custom class prototypes, `WeakMap`/`WeakSet`, DOM nodes, `WebContents`/`BrowserWindow`/`WebFrame`, `process.env`/Stream members.

## `MessageChannelMain`

Main-process equivalent of DOM `MessageChannel`. Sole job: make a connected pair of ports.

| Member | Type | Notes |
|---|---|---|
| `new MessageChannelMain()` | constructor | Creates `{ port1, port2 }`. |
| `channel.port1` | `MessagePortMain` | One end. |
| `channel.port2` | `MessagePortMain` | Other end. |

```js
const { BrowserWindow, MessageChannelMain } = require('electron')
const w = new BrowserWindow()
const { port1, port2 } = new MessageChannelMain()
// Transfer port2 to the renderer via the transfer list (3rd arg).
w.webContents.postMessage('port', null, [port2])
port1.postMessage({ some: 'message' })
```
```js
// renderer: receive the transferred port from event.ports
const { ipcRenderer } = require('electron')
ipcRenderer.on('port', (e) => {
  e.ports[0].onmessage = (messageEvent) => console.log(messageEvent.data)
})
```

## `MessagePortMain`

Main-process equivalent of DOM `MessagePort`, but **extends Node `EventEmitter`** (use `port.on(...)`, not DOM listeners).

| Method | Notes |
|---|---|
| `port.postMessage(message, [transfer])` | `transfer`: `MessagePortMain[]` to hand off. |
| `port.start()` | **Required** — messages are queued until called. |
| `port.close()` | Disconnects the port. |

| Event | Payload | Notes |
|---|---|---|
| `'message'` | `messageEvent` → `{ data: any, ports: MessagePortMain[] }` | Fires on incoming message (after `start()`). |
| `'close'` | — | Electron extension; fires when the remote end closes or is GC'd. (Renderer side: `port.onclose`.) |

Ports transfer **only** via `postMessage` (`ipcRenderer.postMessage`, `webContents.postMessage`); `send`/`invoke` cannot carry them. There is no direct renderer↔renderer IPC — broker through main or hand each renderer one end of a `MessageChannelMain`.

## `webFrameMain`

Look up and message individual frames (incl. iframes) from main. `event.senderFrame` on IPC events is a `WebFrameMain`.

| Static method | Returns | Notes |
|---|---|---|
| `webFrameMain.fromId(processId, routingId)` | `WebFrameMain \| undefined` | By process + routing id. |
| `webFrameMain.fromFrameToken(processId, frameToken)` | `WebFrameMain \| null` | By process id + token string. |

| Instance method | Returns | Notes |
|---|---|---|
| `frame.executeJavaScript(code, userGesture)` | `Promise<any>` | Evaluate in the frame. |
| `frame.reload()` | `boolean` | Reloads; `true` on success. |
| `frame.isDestroyed()` | `boolean` | — |
| `frame.send(channel, …args)` | `void` | Async IPC to this frame's renderer. |
| `frame.postMessage(channel, message, [transfer])` | `void` | Transfer `MessagePortMain[]`. |
| `frame.collectJavaScriptCallStack()` | `Promise<string \| undefined>` | Experimental. |

| Instance property | Type | Notes |
|---|---|---|
| `frame.ipc` | `IpcMain` | Frame-scoped IPC. |
| `frame.url` | `string` | Current URL. |
| `frame.origin` | `string` | RFC 6454 serialized origin. |
| `frame.top` | `WebFrameMain \| null` | Top frame. |
| `frame.parent` | `WebFrameMain \| null` | Parent frame. |
| `frame.frames` | `WebFrameMain[]` | Direct children. |
| `frame.framesInSubtree` | `WebFrameMain[]` | Whole subtree. |
| `frame.frameTreeNodeId` | `Integer` | Browser-global frame id. |
| `frame.name` | `string` | Frame name. |
| `frame.frameToken` | `string` | Unique token. |
| `frame.processId` | `Integer` | Chromium internal process id. |
| `frame.routingId` | `Integer` | Frame routing id. |
| `frame.osProcessId` | `Integer` | OS process id. |
| `frame.visibilityState` | `string` | Document visibility. |
| `frame.detached` | `boolean` | Detached from the tree. |

| Instance event | Notes |
|---|---|
| `'dom-ready'` | Document loaded in the frame. |
