---
name: networking-protocol
description: "Use when making HTTP requests from the main process or serving local files securely — net.fetch/net.request vs Node http, ClientRequest/IncomingMessage, system proxy + NTLM/Kerberos/PAC auth, netLog capture, custom schemes via protocol.registerSchemesAsPrivileged + protocol.handle('app', …) replacing file://, and session (cookies, setProxy, webRequest, setPermissionRequestHandler, setCertificateVerifyProc, partitions). Symptoms: net::ERR_UNKNOWN_URL_SCHEME, proxy ignoré, file:// bloqué, requête réseau main, schéma personnalisé, intercepter les requêtes."
---

# Networking, Protocol & Session

## Overview
Use Chromium's network stack (not Node `http`) from the main/utility process via `net`, so requests automatically inherit the system proxy (PAC/WPAD), client certs, and NTLM/Kerberos/digest auth. Register a privileged `app://` scheme and serve local files with `protocol.handle` — the recommended, secure replacement for `file://`. A `Session` owns the cookies, cache, proxy, permissions, and `webRequest` interception for everything loaded into it.

## When to use
- Fetching APIs or downloading from the **main process** behind a corporate proxy / authenticated proxy.
- Serving your bundled SPA from a real origin (`app://`) instead of `file://`, so `fetch`, service workers, and CORS behave.
- Intercepting, redirecting, or rewriting requests (`session.webRequest`, `protocol.handle`).
- Managing cookies, cache, custom proxy (`setProxy`), permissions, or certificate verification per partition.
- Diagnosing a networking issue by capturing a NetLog with `netLog.startLogging`.

**When NOT to use:** for CSP/`setWindowOpenHandler`/IPC-sender hardening see `security`; for `<webview>`/navigation events see `webcontents-navigation`.

## Quick reference
| API | Purpose |
|---|---|
| `net.fetch(input[, init])` | `Promise<Response>` via Chrome's stack; honors proxy + custom protocols. |
| `net.request(options)` | Returns a `ClientRequest` (streaming, `'login'` for proxy auth). |
| `net.isOnline()` / `net.online` | Coarse connectivity check (`false` is reliable, `true` is not). |
| `protocol.registerSchemesAsPrivileged([…])` | **Before `ready`**: mark a scheme `standard`/`secure`/`supportFetchAPI`/… |
| `protocol.handle(scheme, handler)` | Serve a scheme: `(request) => Response \| Promise<Response>`. |
| `session.defaultSession` / `fromPartition('persist:x')` | Get the default or a named (persistent/in-memory) session. |
| `ses.setProxy({ mode, proxyRules, … })` | Override proxy resolution. |
| `ses.webRequest.onBeforeRequest(filter, cb)` | Intercept/cancel/redirect requests. |
| `ses.setPermissionRequestHandler(cb)` | Approve/deny camera, geolocation, notifications. |
| `netLog.startLogging(path[, opts])` | Capture network events to a NetLog JSON file. |

## Example
```js
// main.js — privileged app:// scheme serving local files, plus a net.fetch through the system proxy.
const { app, protocol, net, BrowserWindow } = require('electron')
const { join } = require('node:path')
const { pathToFileURL } = require('node:url')

// MUST run before 'ready'. `standard` enables relative URLs + a real origin;
// `secure` + `supportFetchAPI` let service workers / fetch / CORS work like https.
protocol.registerSchemesAsPrivileged([
  { scheme: 'app', privileges: { standard: true, secure: true, supportFetchAPI: true } }
])

app.whenReady().then(() => {
  const root = join(__dirname, 'dist') // your built SPA

  protocol.handle('app', (request) => {
    const { pathname } = new URL(request.url) // e.g. app://bundle/index.html
    // Resolve INSIDE root and reject path traversal before delegating to net.fetch(file://).
    const filePath = join(root, pathname === '/' ? 'index.html' : pathname)
    if (!filePath.startsWith(root)) return new Response('Forbidden', { status: 403 })
    return net.fetch(pathToFileURL(filePath).toString()) // net handles streaming + mime
  })

  const win = new BrowserWindow()
  win.loadURL('app://bundle/index.html') // real origin, NOT file://

  // net.fetch uses Chromium's stack: system proxy (PAC/WPAD) + NTLM/Kerberos auth for free.
  net.fetch('https://api.example.com/health')
    .then((res) => res.json())
    .then((data) => console.log('online:', net.isOnline(), data))
})
```

## Common mistakes
- **Calling `protocol.registerSchemesAsPrivileged` after `app.whenReady()`** — it's a no-op then; register at top level before `ready`, and remember `protocol.handle` is what actually serves bytes.
- **Reaching for Node `http`/`https`/`node-fetch` in main** — those bypass the system proxy, client certs, and proxy auth. Use `net.fetch`/`net.request`; handle authenticated proxies via the `ClientRequest` `'login'` event.
- **Path traversal in a `protocol.handle` handler** — always resolve against a root dir and verify `startsWith(root)` before serving, or `app://../../etc/passwd` leaks files.
- **Privilege flags don't auto-apply** — `corsEnabled`, `bypassCSP`, `stream`, `codeCache` only take effect if listed in `registerSchemesAsPrivileged`; setting them later does nothing.
- **Expecting `net.fetch` to support `data:`/`blob:`** — it doesn't, `integrity` is ignored, and `.type`/`.url` on the response are unreliable.
- **Treating in-memory partitions as persistent** — only `persist:` partitions survive restart; plain `fromPartition('x')` is wiped on exit.

## Reference
Full API tables: [reference.md](reference.md)
