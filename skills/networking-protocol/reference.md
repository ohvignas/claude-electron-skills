# Networking, Protocol & Session — API reference (Electron 42)

Source: https://www.electronjs.org/docs/latest/api/net, /api/client-request, /api/net-log, /api/protocol, /api/session — pinned to Electron 42 (v42.3.2).

## `net`

Client-side HTTP/HTTPS over **Chromium's** network library (not Node `http`). Available in **main** and **utility** processes. Inherits the system proxy (PAC/WPAD), client certificates, and NTLM / Kerberos / digest proxy auth automatically — the reason to prefer it over Node `http`/`https`.

| Method | Returns | Notes |
|---|---|---|
| `net.request(options)` | `ClientRequest` | `options` is a `ClientRequestConstructorOptions` object **or** a URL string. Forwarded to the `ClientRequest` constructor. |
| `net.fetch(input[, init])` | `Promise<GlobalResponse>` | Like renderer `fetch()` but on Chrome's stack. `input`: `string \| GlobalRequest`. `init`: `RequestInit & { bypassCustomProtocolHandlers?: boolean }`. Supports custom protocols and `file:`. |
| `net.isOnline()` | `boolean` | `false` is a strong "offline" signal; `true` is **inconclusive**. |
| `net.resolveHost(host[, options])` | `Promise<ResolvedHost>` | Resolves IPs via the default session. |

| Property | Type | Notes |
|---|---|---|
| `net.online` | `boolean` (readonly) | Same caveats as `net.isOnline()`. |

`net.fetch` limitations: **no** `data:` / `blob:` schemes; `integrity` is **ignored**; response `.type` and `.url` are **incorrect**.

`net.resolveHost` options: `queryType` `'A' \| 'AAAA'`; `source` `'any' \| 'system' \| 'dns' \| 'mdns' \| 'localOnly'`; `cacheUsage` `'allowed' \| 'staleAllowed' \| 'disallowed'`; `secureDnsPolicy` `'allow' \| 'disable'`.

## `ClientRequest`

`new ClientRequest(options)` — also produced by `net.request`. A writable stream; emits `'response'` with an `IncomingMessage`.

### Constructor options (`ClientRequestConstructorOptions`)
| Option | Type | Notes |
|---|---|---|
| `method` | `string` | Default `GET`. |
| `url` | `string` | Absolute URL with protocol. |
| `headers` | `Record<string, string \| string[]>` | Initial headers. |
| `session` | `Session` | Session to associate the request with. |
| `partition` | `string` | Partition name (ignored if `session` is set). Default `''`. |
| `credentials` | `string` | `'include'` \| `'omit'` \| `'same-origin'`. |
| `useSessionCookies` | `boolean` | Send the session's cookies. |
| `bypassCustomProtocolHandlers` | `boolean` | Skip handlers registered via `protocol`. |
| `protocol` | `string` | `'http:'` (default) or `'https:'`. |
| `host` | `string` | `'hostname:port'`. |
| `hostname` | `string` | Server host. |
| `port` | `Integer` | Server port. |
| `path` | `string` | URL path portion. |
| `redirect` | `string` | `'follow'` (default) \| `'error'` \| `'manual'`. |
| `origin` | `string` | Request origin URL. |
| `referrerPolicy` | `string` | Default `'strict-origin-when-cross-origin'`. |
| `cache` | `string` | Cache mode. |
| `priority` | `string` | Default `'idle'`. |
| `priorityIncremental` | `boolean` | RFC 9218 incremental flag. Default `true`. |

### Instance methods
| Method | Returns | Notes |
|---|---|---|
| `setHeader(name, value)` | `void` | Before first `write`. |
| `getHeader(name)` | `string` | Read a set header. |
| `removeHeader(name)` | `void` | Before first `write`. |
| `write(chunk[, encoding][, callback])` | `boolean` | Append body data. |
| `end([chunk][, encoding][, callback])` | `this` | Send the final chunk. |
| `abort()` | `void` | Cancel the transaction. |
| `followRedirect()` | `void` | Continue a redirect during a `'redirect'` event (with `redirect: 'manual'`). |
| `getUploadProgress()` | `Object` | `{ active, started, current, total }`. |

| Property | Type | Notes |
|---|---|---|
| `chunkedEncoding` | `boolean` | HTTP chunked transfer; read/write before first `write`. |

### Events
| Event | Payload | Notes |
|---|---|---|
| `'response'` | `(response: IncomingMessage)` | Response received. |
| `'login'` | `(authInfo, callback)` | Auth/proxy challenge. Call `callback(username, password)` to authenticate. |
| `'redirect'` | `(statusCode, method, redirectUrl, responseHeaders)` | On a redirect; with `redirect: 'manual'` call `followRedirect()` to proceed. |
| `'finish'` | — | Last chunk written. |
| `'abort'` | — | Request aborted. |
| `'error'` | `(error: Error)` | Request failed. |
| `'close'` | — | Final event of the transaction. |

## `IncomingMessage`

Readable stream emitted in the `'response'` event.

| Property | Type | Notes |
|---|---|---|
| `statusCode` | `Integer` | HTTP status. |
| `statusMessage` | `string` | Status text. |
| `headers` | `Record<string, string \| string[]>` | Response headers. |
| `httpVersion` | `string` | e.g. `'1.1'`. |
| `httpVersionMajor` | `Integer` | — |
| `httpVersionMinor` | `Integer` | — |
| `rawHeaders` | `string[]` | Unprocessed name/value pairs. |

| Event | Payload | Notes |
|---|---|---|
| `'data'` | `(chunk: Buffer)` | Body chunk. |
| `'end'` | — | Response complete. |
| `'error'` | `(error: Error)` | Receive error. |
| `'aborted'` | — | Request aborted mid-response. |

## `netLog`

Capture network events for a session into a NetLog file (open it in `chrome://net-export` / `netlog_viewer`).

| Method | Returns | Notes |
|---|---|---|
| `netLog.startLogging(path[, options])` | `Promise<void>` | Begin recording to `path`. |
| `netLog.stopLogging()` | `Promise<void>` | Stop and flush to disk. |

| Property | Type | Notes |
|---|---|---|
| `netLog.currentlyLogging` | `boolean` (readonly) | Whether capture is active. |

`startLogging` options: `captureMode` `'default'` (metadata only) \| `'includeSensitive'` (cookies + auth) \| `'everything'` (all socket bytes); `maxFileSize` (number) — auto-stops at this size.

## `protocol`

Register and serve custom schemes. `protocol.handle` is the modern API; the `register*`/`intercept*` family below is deprecated in its favor.

| Method | Returns | Notes |
|---|---|---|
| `protocol.registerSchemesAsPrivileged(customSchemes)` | `void` | **Call before `app` `'ready'`, once.** Each entry: `{ scheme, privileges }`. |
| `protocol.handle(scheme, handler)` | `void` | `handler: (request: GlobalRequest) => GlobalResponse \| Promise<GlobalResponse>`. Use `net.fetch` inside to delegate. |
| `protocol.unhandle(scheme)` | `void` | Remove a `handle` handler. |
| `protocol.isProtocolHandled(scheme)` | `boolean` | Whether `scheme` has a handler. |

### `privileges` (for `registerSchemesAsPrivileged`)
| Privilege | Effect |
|---|---|
| `standard` | RFC 3986 generic URI syntax; enables relative-URL resolution and a real origin. |
| `secure` | Treated as a secure scheme (like `https`). |
| `bypassCSP` | Resources bypass Content-Security-Policy. |
| `allowServiceWorkers` | Permits ServiceWorker registration. |
| `supportFetchAPI` | Enables the Fetch API for the scheme. |
| `corsEnabled` | Enables CORS for the scheme. |
| `stream` | Streaming responses for `<video>`/`<audio>` buffering. |
| `codeCache` | Enables the V8 code cache. |

### Deprecated (use `protocol.handle` / `session.protocol` instead)
`registerFileProtocol`, `registerBufferProtocol`, `registerStringProtocol`, `registerHttpProtocol`, `registerStreamProtocol`, `unregisterProtocol`, `isProtocolRegistered`, `interceptFileProtocol`, `interceptStringProtocol`, `interceptBufferProtocol`, `interceptHttpProtocol`, `interceptStreamProtocol`, `uninterceptProtocol`, `isProtocolIntercepted`.

## `session`

### Getting a session
| Accessor | Returns | Notes |
|---|---|---|
| `session.defaultSession` | `Session` | App default; available after `app.whenReady`. |
| `session.fromPartition(partition[, options])` | `Session` | `persist:`-prefixed = on-disk persistent; unprefixed = in-memory; `''` = default. Reuses an existing match. |
| `session.fromPath(path[, options])` | `Session` | Session backed by an absolute dir path. Reuses an existing match. |

`options` may include `cache` (boolean) to enable/disable HTTP cache.

### Headline `Session` instance members
| Member | Returns | Notes |
|---|---|---|
| `ses.cookies` | `Cookies` (readonly) | `.get(filter)`, `.set(details)`, `.remove(url, name)`, `.flushStore()`; event `'changed'`. |
| `ses.protocol` | `Protocol` (readonly) | Per-session `handle`/`registerSchemesAsPrivileged`-equivalent. |
| `ses.webRequest` | `WebRequest` (readonly) | Interception hooks (see below). |
| `ses.setProxy(config)` | `Promise<void>` | See `ProxyConfig`. |
| `ses.resolveProxy(url)` | `Promise<string>` | Resolved proxy for `url`. |
| `ses.forceReloadProxyConfig()` | `Promise<void>` | Re-read system/PAC config. |
| `ses.clearCache()` | `Promise<void>` | Clear HTTP cache. |
| `ses.getCacheSize()` | `Promise<Integer>` | Cache size in bytes. |
| `ses.clearStorageData([options])` | `Promise<void>` | `{ origin, storages }`. |
| `ses.clearAuthCache()` | `Promise<void>` | Clear HTTP auth cache. |
| `ses.clearHostResolverCache()` | `Promise<void>` | Clear DNS cache. |
| `ses.setCertificateVerifyProc(proc)` | `void` | Custom TLS verification (see below). |
| `ses.setPermissionRequestHandler(handler)` | `void` | Approve/deny permission **requests**. |
| `ses.setPermissionCheckHandler(handler)` | `void` | Synchronous permission **checks**. |
| `ses.setUserAgent(userAgent[, acceptLanguages])` | `void` | Override UA. |
| `ses.getUserAgent()` | `string` | Current UA. |
| `ses.setDownloadPath(path)` | `void` | Default download dir. |
| `ses.setSpellCheckerLanguages(languages)` | `void` | Enable spellcheck langs. |
| `ses.registerPreloadScript(script)` | `string` | Register a preload (replaces deprecated `setPreloads`). |
| `ses.extensions.loadExtension(path[, options])` | `Promise<Extension>` | Load a Chrome extension (replaces deprecated `ses.loadExtension`). |

### `ProxyConfig` (for `ses.setProxy`)
| Field | Type | Notes |
|---|---|---|
| `mode` | `string` | `'direct'` \| `'auto_detect'` \| `'pac_script'` \| `'fixed_servers'` \| `'system'`. |
| `pacScript` | `string` | PAC URL (mode `'pac_script'`). |
| `proxyRules` | `string` | Servers (mode `'fixed_servers'`), e.g. `'http=foopy:80;ftp=foopy2'` or `'[scheme://]host[:port]'`. |
| `proxyBypassRules` | `string` | Hosts that bypass the proxy. |

### `setPermissionRequestHandler(handler)`
`handler(webContents, permission, callback, details)` → call `callback(granted: boolean)`. `permission` examples: `'notifications'`, `'geolocation'`, `'media'`, `'display-capture'`, `'midiSysex'`. `details` carries permission-specific data. Pass `null` to clear (default: all requests **approved**).

### `setCertificateVerifyProc(proc)`
`proc(request, callback)` where `request` = `{ hostname, certificate, validatedCertificate, isIssuedByKnownRoot, verificationResult, errorCode }`. Call `callback(verificationResult: number)`: `0` = success, `-2` = fail, `-3` = use Chromium's result. Pass `null` to reset.

### `clearStorageData(options)`
`storages`: `'cookies'`, `'filesystem'`, `'indexdb'`, `'localstorage'`, `'shadercache'`, `'websql'`, `'serviceworkers'`, `'cachestorage'`. Plus `origin` (string).

### `webRequest` hooks (`ses.webRequest.<hook>([filter, ]listener)`)
Each takes an optional `filter` (`{ urls: string[] }`) and a listener `(details, callback?)`. The listener may rewrite/cancel by returning via `callback`.
| Hook | Can modify | Notes |
|---|---|---|
| `onBeforeRequest` | cancel / `redirectURL` | Earliest hook. |
| `onBeforeSendHeaders` | cancel / `requestHeaders` | Before headers sent. |
| `onSendHeaders` | — (observe) | Headers about to go out. |
| `onHeadersReceived` | cancel / `responseHeaders` / `statusLine` | Inject CSP, rewrite headers. |
| `onResponseStarted` | — (observe) | First byte received. |
| `onBeforeRedirect` | — (observe) | A redirect is about to happen. |
| `onCompleted` | — (observe) | Request finished. |
| `onErrorOccurred` | — (observe) | Request failed. |

Only **one** listener per hook; pass `null` to remove. Full method signatures: `/docs/latest/api/web-request`.

### Key `Session` events
| Event | Payload | Notes |
|---|---|---|
| `'will-download'` | `(event, item: DownloadItem, webContents)` | Configure/cancel a download. |
| `'preconnect'` | `(event, preconnectUrl, allowCredentials)` | Renderer requested preconnect. |
| `'extension-loaded'` | `(event, extension)` | Extension loaded. |
| `'extension-unloaded'` | `(event, extension)` | Extension removed. |
| `'select-hid-device'` | `(event, details, callback)` | Choose a HID device. |
| `'select-serial-port'` | `(event, portList, webContents, callback)` | Choose a serial port. |
| `'select-usb-device'` | `(event, details, callback)` | Choose a USB device. |
| `'file-system-access-restricted'` | `(event, details, callback)` | File System Access blocked. |

### Partitions
- `persist:name` → on-disk persistent session shared by all pages using that partition.
- `name` (unprefixed) → in-memory session, discarded on app exit.
- `''` (empty) → the app's default session.
