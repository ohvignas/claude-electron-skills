---
name: crash-diagnostics
description: "Use when an Electron app crashes, the renderer/GPU/utility process dies, or you need minidumps and traces — `crashReporter.start`, `render-process-gone`/`child-process-gone`, `app.getAppMetrics()`, `contentTracing`, `app.getPath('crashDumps')`, Crashpad, `getLastCrashReport`. Symptoms: \"renderer process gone\", white screen on crash, oom/abnormal-exit, \"Aw, Snap\", process killed, fenêtre qui plante, minidump/.dmp, trace chrome://tracing."
---

# Crash Reporting & Diagnostics

## Overview
Electron runs many OS processes (main, renderers, GPU, utility) that can crash independently. The mental model: **arm `crashReporter` first thing in `main` so Crashpad writes minidumps, then listen for `render-process-gone`/`child-process-gone`**, and use `app.getAppMetrics()` + `contentTracing` to diagnose CPU/memory/jank.

## When to use
- A renderer shows a white/blank screen or "Aw, Snap"; the window dies but the app keeps running.
- You see `render-process-gone` with `reason: 'crashed'`, `'oom'`, or `'abnormal-exit'`, or a GPU/utility `child-process-gone`.
- You need crash dumps (minidumps / `.dmp`) collected locally or uploaded to a symbol server.
- You're hunting a memory leak or CPU spike and want per-process numbers or a `chrome://tracing` trace.

**When NOT to use:** for startup slowness/jank without a crash, see `performance`; for normal quit handling, see `app-lifecycle`.

## Quick reference
| API | Purpose |
|---|---|
| `crashReporter.start({ submitURL, uploadToServer, compress, globalExtra })` | Arm Crashpad — call **before** `app.whenReady()`, in every process |
| `crashReporter.getLastCrashReport()` / `getUploadedReports()` | Read recorded/uploaded crash IDs + dates |
| `crashReporter.addExtraParameter(key, value)` | Attach metadata (≤39 B key) to future dumps |
| `app.getPath('crashDumps')` | Where Crashpad stores minidumps (`Crashpad/` under userData) |
| `webContents.on('render-process-gone', …)` / `app.on('render-process-gone', …)` | React to a dead renderer (`details.reason`, `exitCode`) |
| `app.on('child-process-gone', …)` | React to dead GPU/utility/Pepper process |
| `app.getAppMetrics()` | Per-process `cpu` + `memory` snapshot |
| `contentTracing.startRecording` / `stopRecording` | Produce a trace for `chrome://tracing` |

## Example
```js
// main.js — arm crash reporting BEFORE the app is ready, then watch for deaths.
const { app, crashReporter, BrowserWindow } = require('electron')

// MUST run as early as possible so Crashpad is initialized before any crash.
crashReporter.start({
  // Local-only: keep minidumps on disk, never POST them anywhere.
  uploadToServer: false,
  // submitURL is required by the API even when uploadToServer is false.
  submitURL: 'https://example.invalid/crashes',
  compress: true,
  // globalExtra is attached to EVERY process's dump (renderers included).
  globalExtra: { _companyName: 'Acme', appBuild: app.getVersion() }
})

app.whenReady().then(() => {
  const win = new BrowserWindow({ width: 900, height: 600 })
  win.loadFile('index.html')

  // Did we crash last run? Surface the dump that landed in app.getPath('crashDumps').
  const last = crashReporter.getLastCrashReport()
  if (last) console.log('Previous crash:', last.id, new Date(last.date))

  // Per-webContents handler: only THIS renderer's death, with the reason enum.
  win.webContents.on('render-process-gone', (_event, details) => {
    console.error('Renderer gone:', details.reason, details.exitCode)
    // 'crashed' | 'oom' | 'abnormal-exit' → reload; 'clean-exit' is expected.
    if (details.reason !== 'clean-exit') win.reload()
  })
})

// App-wide handler covers GPU / utility / Pepper plugin processes too.
app.on('child-process-gone', (_event, details) => {
  console.error('Child gone:', details.type, details.reason, details.exitCode)
})
```

**Privacy note:** minidumps capture process memory at the crash site — they can contain in-flight secrets, tokens, or user data. Treat dumps and any `submitURL` endpoint as sensitive; prefer `uploadToServer: false` unless you control the receiving server.

## Common mistakes
- **Starting `crashReporter` too late** (after windows load). Crashes before init produce no dump — start it at the very top of `main`.
- **Forgetting renderer/utility processes.** Under sandbox/context isolation, expose any renderer-side call via a preload + `contextBridge`; `globalExtra` arms child dumps.
- **Omitting `submitURL`.** It's required by the API even with `uploadToServer: false`; leaving it out throws.
- **Using deprecated `webContents` `'crashed'`.** Use `'render-process-gone'` and switch on `details.reason`.

## Reference
Full API tables: [reference.md](reference.md)
