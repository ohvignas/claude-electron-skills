# Electron Security — API reference (Electron 42)

Source: https://www.electronjs.org/docs/latest/tutorial/security, https://www.electronjs.org/docs/latest/tutorial/context-isolation, https://www.electronjs.org/docs/latest/tutorial/fuses, https://www.electronjs.org/docs/latest/api/session — pinned to Electron 42.

> The `/docs/latest/api/fuses` slug 404s in v42; the fuses table below comes from `/docs/latest/tutorial/fuses`.

## 1. Official security checklist

The official checklist has **20 items**. `item → why → how`.

| # | Item | Why it matters | How to satisfy it |
|---|---|---|---|
| 1 | Only load secure content | HTTPS/WSS/FTPS give integrity + encryption; plain HTTP/WS/FTP can be tampered with in transit. | `loadURL('https://…')`; never load remote `http://`. |
| 2 | Do not enable Node.js integration for remote content | An XSS in a renderer with Node can "jump out of the renderer" into RCE on the host. | Keep `nodeIntegration: false`; expose narrow APIs via a `preload` + `contextBridge`. |
| 3 | Enable Context Isolation | Runs preload + Electron internals in a separate JS context from the page (default since Electron 12). | `contextIsolation: true`. |
| 4 | Enable process sandboxing | Chromium OS sandbox sharply limits what a compromised renderer can touch (default since Electron 20). | `sandbox: true`. |
| 5 | Handle session permission requests from remote content | Electron auto-approves all permission requests unless you install a handler. | `ses.setPermissionRequestHandler((wc, perm, cb) => …)`. |
| 6 | Do not disable `webSecurity` | Disabling it turns off the same-origin policy and other protections. | Leave `webSecurity: true` (default). |
| 7 | Define a Content-Security-Policy | Extra layer against XSS and data-injection; restricts script/style/connect sources. | `onHeadersReceived` header **or** a `<meta http-equiv="Content-Security-Policy">` tag. |
| 8 | Do not enable `allowRunningInsecureContent` | Loading insecure sub-resources on an HTTPS page defeats HTTPS guarantees. | Leave `allowRunningInsecureContent: false` (default). |
| 9 | Do not enable experimental features | Experimental Chromium features may be unstable/insecure. | Do not set `experimentalFeatures`. |
| 10 | Do not use `enableBlinkFeatures` | Off-by-default Blink features usually were disabled for good reason. | Do not set `enableBlinkFeatures`. |
| 11 | Do not use `allowpopups` for `<webview>` | Principle of least privilege — don't let pages spawn popups they don't need. | Omit `allowpopups` on `<webview>`. |
| 12 | Verify `<webview>` options before creation | A `<webview>` spins up its own renderer with its own `webPreferences`. | On `will-attach-webview`: `delete webPreferences.preload`, force `nodeIntegration = false`, validate `params.src`. |
| 13 | Disable or limit navigation | Navigation is an attack vector; an attacker can redirect your app off-origin. | `contents.on('will-navigate', (e, url) => { if offOrigin e.preventDefault() })`. |
| 14 | Disable or limit creation of new windows | New `webContents` can be spawned with extra privileges. | `contents.setWindowOpenHandler(() => ({ action: 'deny' }))`; open trusted links via `shell.openExternal`. |
| 15 | Do not use `shell.openExternal` with untrusted content | Improper use can run arbitrary commands on the host. | Validate the URL; prefer hardcoded/allow-listed URLs. |
| 16 | Use a current version of Electron | Old Chromium/Node bundles have known, exploitable CVEs. | Track the latest stable major; read Breaking Changes when upgrading. |
| 17 | Validate the `sender` of all IPC messages | Any web frame can send IPC; privileged handlers must not trust arbitrary frames. | Check `event.senderFrame.url` host before acting (`validateSender`). |
| 18 | Avoid usage of the `file://` protocol | `file://` pages get extra privileges and can read every file on the machine. | Serve local pages with a custom scheme via `protocol.handle`. |
| 19 | Check which fuses you can change | Fuses like `runAsNode`/`nodeCliInspect` let the binary behave differently from the CLI. | Flip fuses with `@electron/fuses` (see §3). |
| 20 | Do not expose Electron APIs to untrusted web content | Exposing raw `ipcRenderer.on`/`send` hands the page the whole IPC system. | Wrap each channel in a specific function inside `contextBridge.exposeInMainWorld`. |

## 2. Security-relevant `webPreferences` flags

| Flag | Type | Secure value | Default (Electron 42) | Notes |
|---|---|---|---|---|
| `contextIsolation` | `boolean` | `true` | `true` | Separates preload/Electron context from the page. Required for `contextBridge`. |
| `nodeIntegration` | `boolean` | `false` | `false` | Node globals in the renderer. Keep off for any untrusted content. |
| `nodeIntegrationInWorker` | `boolean` | `false` | `false` | Node in web workers. |
| `nodeIntegrationInSubFrames` | `boolean` | `false` | `false` | Node in iframes/sub-frames. |
| `sandbox` | `boolean` | `true` | `true` | Chromium OS sandbox. A sandboxed preload has a limited Node subset (`require`, IPC). |
| `webSecurity` | `boolean` | `true` | `true` | Same-origin policy + other protections. **Never disable.** |
| `allowRunningInsecureContent` | `boolean` | `false` | `false` | Load HTTP sub-resources on an HTTPS page. |
| `experimentalFeatures` | `boolean` | `false` | `false` | Unsupported Chromium features. |
| `enableBlinkFeatures` | `string` | unset | unset | Comma-separated off-by-default Blink features. |
| `disableBlinkFeatures` | `string` | optional | unset | Can be used to turn *off* features (safe direction). |
| `webviewTag` | `boolean` | `false` | `false` | Enables the `<webview>` tag; leave off unless needed. |
| `preload` | `string` | absolute path | unset | Privileged bridge script; the only place to expose APIs. |
| `safeDialogs` | `boolean` | `true` | `false` | Throttles abusive `alert`/`confirm` loops. |

## 3. `@electron/fuses` flags

Build-time toggles baked into the Electron binary. Flip with `flipFuses` from `@electron/fuses`; identifiers come from `FuseV1Options` and the version from `FuseVersion.V1`.

| `FuseV1Options` | Property name | Default | What it does | Hardening guidance |
|---|---|---|---|---|
| `RunAsNode` | `runAsNode` | Enabled | Honors `ELECTRON_RUN_AS_NODE` to run the binary as a plain Node process. | **Disable** (use Utility Processes instead). |
| `EnableCookieEncryption` | `cookieEncryption` | Disabled | OS-level encryption of the cookie store at rest. | **Enable.** |
| `EnableNodeOptionsEnvironmentVariable` | `nodeOptions` | Enabled | Honors `NODE_OPTIONS` and `NODE_EXTRA_CA_CERTS`. | **Disable** in production. |
| `EnableNodeCliInspectArguments` | `nodeCliInspect` | Enabled | Honors `--inspect`/`--inspect-brk` and `SIGUSR1`. | **Disable.** |
| `EnableEmbeddedAsarIntegrityValidation` | `embeddedAsarIntegrityValidation` | Disabled | Validates `app.asar` contents on macOS and Windows. | **Enable** (pair with `OnlyLoadAppFromAsar`). |
| `OnlyLoadAppFromAsar` | `onlyLoadAppFromAsar` | Disabled | Only loads app code from `app.asar` (ignores `app/` and `app.asar.unpacked` search paths). | **Enable** — with integrity validation, makes loading non-validated code impossible. |
| `LoadBrowserProcessSpecificV8Snapshot` | `loadBrowserProcessSpecificV8Snapshot` | Disabled | Main process loads a separate `browser_v8_context_snapshot.bin`. | Leave default unless you ship a custom main-process snapshot. |
| `GrantFileProtocolExtraPrivileges` | `grantFileProtocolExtraPrivileges` | Enabled | Gives `file://` pages extra capabilities (Service Workers, relaxed CORS, etc.). | **Disable** — use a custom protocol instead. |
| `WasmTrapHandlers` | n/a (advanced) | Enabled | Uses V8 signal handlers for WebAssembly out-of-bounds traps. | Leave default. |

```js
// forge.config.js / afterPack — flip fuses on the packaged binary.
const { flipFuses, FuseVersion, FuseV1Options } = require('@electron/fuses')

await flipFuses(require('electron'), {
  version: FuseVersion.V1,
  resetAdHocDarwinSignature: true,        // re-sign after editing the binary on macOS
  [FuseV1Options.RunAsNode]: false,
  [FuseV1Options.EnableCookieEncryption]: true,
  [FuseV1Options.EnableNodeOptionsEnvironmentVariable]: false,
  [FuseV1Options.EnableNodeCliInspectArguments]: false,
  [FuseV1Options.EnableEmbeddedAsarIntegrityValidation]: true,
  [FuseV1Options.OnlyLoadAppFromAsar]: true,
  [FuseV1Options.GrantFileProtocolExtraPrivileges]: false
})
```

`@electron-forge/plugin-fuses` ships in Electron Forge templates and runs this for you at package time; with electron-builder, call `flipFuses` from an `afterPack` hook.

## 4. `session` security APIs

`session.defaultSession` is the app-wide session, available after `app.whenReady()`. Per-partition sessions: `session.fromPartition('persist:name')`.

| Method | Signature | Notes |
|---|---|---|
| `setPermissionRequestHandler` | `(handler: ((webContents, permission, callback: (granted: boolean) => void, details) => void) \| null)` | Called on each request. **Default: all requests approved.** |
| `setPermissionCheckHandler` | `(handler: ((webContents, permission, requestingOrigin, details) => boolean) \| null)` | Synchronous pre-check; return `true`/`false`. |
| `setDevicePermissionHandler` | `(handler: ((details) => boolean) \| null)` | Gates HID/serial/USB; `details.deviceType` is `'hid' \| 'serial' \| 'usb'`. |
| `webRequest.onHeadersReceived` | `(listener: ((details, callback: (response) => void) => void) \| null)` | Inject/modify response headers, e.g. `Content-Security-Policy`. |
| `protocol.handle` | `(scheme, handler)` | Serve local content over a custom scheme instead of `file://`. |

**Permission strings** (`setPermissionRequestHandler` / `setPermissionCheckHandler`): `'clipboard-read'`, `'clipboard-sanitized-write'`, `'display-capture'`, `'fullscreen'`, `'geolocation'`, `'idle-detection'`, `'media'`, `'mediaKeySystem'`, `'midi'`, `'midiSysex'`, `'notifications'`, `'pointerLock'`, `'keyboardLock'`, `'openExternal'`, `'speaker-selection'`, `'storage-access'`, `'top-level-storage-access'`, `'window-management'`, `'fileSystem'`, `'unknown'`.

```js
// Deny everything except notifications from a trusted origin.
session.defaultSession.setPermissionRequestHandler((webContents, permission, callback) => {
  const { protocol, host } = new URL(webContents.getURL())
  if (protocol !== 'https:' || host !== 'example.com') return callback(false)
  callback(permission === 'notifications')
})
```

## 5. IPC sender validation & `contextBridge`

```js
// main: validate every privileged IPC call by frame origin.
ipcMain.handle('get-secrets', (event) => {
  if (!validateSender(event.senderFrame)) return null
  return getSecrets()
})
function validateSender (frame) {
  return new URL(frame.url).host === 'electronjs.org'
}
```

```js
// preload: expose wrapped callbacks, never raw ipcRenderer.on/send.
const { contextBridge, ipcRenderer } = require('electron')
contextBridge.exposeInMainWorld('electronAPI', {
  loadPreferences: () => ipcRenderer.invoke('load-prefs'),
  onUpdateCounter: (cb) => ipcRenderer.on('update-counter', (_e, value) => cb(value))
})
```
