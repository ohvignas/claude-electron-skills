# Crash Reporting & Diagnostics — API reference (Electron 42)

Source: https://www.electronjs.org/docs/latest/api/crash-reporter, https://www.electronjs.org/docs/latest/api/content-tracing, https://www.electronjs.org/docs/latest/api/app, https://www.electronjs.org/docs/latest/api/web-contents — pinned to Electron 42.

## `crashReporter` (main process)

Initialize crash collection with the Crashpad handler. Methods are main-process-only unless noted. Trigger a synthetic crash for testing with `process.crash()`.

### Methods

| Signature | Returns | Notes |
|---|---|---|
| `crashReporter.start(options)` | `void` | Must be called **early in `main`**, before `app.whenReady()`, so Crashpad is armed before any crash. See options table below. |
| `crashReporter.getLastCrashReport()` | `CrashReport \| null` | The most recent uploaded report; `{ date: Date, id: string }`. |
| `crashReporter.getUploadedReports()` | `CrashReport[]` | All uploaded reports (date + id). |
| `crashReporter.getUploadToServer()` | `boolean` | Current upload setting. Throws before `start()`. |
| `crashReporter.setUploadToServer(uploadToServer)` | `void` | `uploadToServer` `boolean`. Toggle uploads at runtime. |
| `crashReporter.addExtraParameter(key, value)` | `void` | Attach metadata to future dumps. `key` ≤ 39 bytes; `value` ≤ 20,320 bytes. Callable from main **and** renderer. |
| `crashReporter.removeExtraParameter(key)` | `void` | Drop a key (≤ 39 bytes) from future reports. |
| `crashReporter.getParameters()` | `Record<string, string>` | Current extra parameters. |

### `crashReporter.start(options)` options

| Option | Type | Default | Notes |
|---|---|---|---|
| `submitURL` | `string` | — | POST endpoint for minidumps. **Required unless `uploadToServer` is `false`** (still required by the API signature; omitting throws). |
| `productName` | `string` | `app.name` | Product name recorded in the report. |
| `uploadToServer` | `boolean` | `true` | When `false`, dumps are collected locally only (no network POST). |
| `ignoreSystemCrashHandler` | `boolean` | `false` | If `true`, crashes are not forwarded to the system crash handler after Crashpad. |
| `rateLimit` | `boolean` | `false` | _macOS / Windows._ Limit uploads to 1/hour. |
| `compress` | `boolean` | `true` | Gzip the upload (`Content-Encoding: gzip`). |
| `extra` | `Record<string, string>` | — | Process-specific extra params. Key ≤ 39 bytes; value ≤ 127 bytes. Renderer values set here are not synced to the main process. |
| `globalExtra` | `Record<string, string>` | — | Extra params applied to **all** processes, set once at `start()` and not changeable later. Keys starting with `__` are reserved. |
| `companyName` | `string` | — | **Deprecated** — use `globalExtra: { _companyName: '…' }`. |

### `CrashReport` structure

| Property | Type | Notes |
|---|---|---|
| `date` | `Date` | When the report was recorded. |
| `id` | `string` | Crash report ID returned by the collection server. |

### Storage & platform notes

- Minidumps are stored in a `Crashpad/` directory under the app's user-data dir. Resolve it with `app.getPath('crashDumps')`; override with `app.setPath('crashDumps', '/path')`.
- **Renderer/sandbox:** with `contextIsolation` enabled, call `crashReporter` APIs from a preload script and expose them via `contextBridge`. `globalExtra` arms child-process dumps automatically.

## `contentTracing` (main process, after `ready`)

Collects Chromium tracing data. Only usable after the app's `ready` event. Output loads in `chrome://tracing`. Electron adds a non-default `"electron"` category.

### Methods

| Signature | Returns | Notes |
|---|---|---|
| `contentTracing.getCategories()` | `Promise<string[]>` | Category groups, resolved once child processes acknowledge. |
| `contentTracing.startRecording(options)` | `Promise<void>` | `options`: `TraceConfig \| TraceCategoriesAndOptions`. Resolves once all child processes start recording (resolves immediately if already recording). |
| `contentTracing.stopRecording([resultFilePath])` | `Promise<string>` | Stops recording everywhere; resolves with the path to the trace file (a temp file if `resultFilePath` omitted). Load it in `chrome://tracing`. |
| `contentTracing.getTraceBufferUsage()` | `Promise<{ value: number, percentage: number }>` | Max trace buffer usage as an absolute value + percentage. |
| `contentTracing.enableHeapProfiling([options])` | `Promise<void>` | _Experimental._ Enables heap profiling for MemoryInfra traces; must run **before** `startRecording()`. |

### `TraceConfig` (preferred) options

| Property | Type | Notes |
|---|---|---|
| `recording_mode` | `string` | e.g. `'record-until-full'`, `'record-continuously'`, `'record-as-much-as-possible'`, `'trace-to-console'`. |
| `included_categories` | `string[]` | Category patterns to enable (supports `*` wildcards). |
| `excluded_categories` | `string[]` | Category patterns to disable. |
| `trace_buffer_size_in_kb` | `number` | Max trace buffer size. |
| `enable_systrace` | `boolean` | Include system trace events. |
| `histogram_names` | `string[]` | Histograms to report at trace end. |

### `TraceCategoriesAndOptions` (legacy) options

| Property | Type | Notes |
|---|---|---|
| `categoryFilter` | `string` | Comma-separated category filter, e.g. `'-*,disabled-by-default-devtools.timeline'`. |
| `traceOptions` | `string` | Comma-separated controls, e.g. `'record-until-full,enable-sampling'`. |

## `app` — crash events & process metrics

### Methods

| Signature | Returns | Notes |
|---|---|---|
| `app.getAppMetrics()` | `ProcessMetric[]` | Per-process CPU + memory snapshot for every Electron process. |
| `app.getPath(name)` | `string` | For `name = 'crashDumps'`, returns the directory where crash dumps are stored. |
| `app.setPath(name, path)` | `void` | Override a special directory (e.g. `'crashDumps'`). Throws if `path` does not exist. |
| `app.getVersion()` | `string` | App version (handy as `globalExtra` metadata). |

### `ProcessMetric` structure (from `app.getAppMetrics()`)

| Property | Type | Notes |
|---|---|---|
| `pid` | `Integer` | OS process id. |
| `type` | `string` | `'Browser'`, `'Tab'` (renderer), `'Utility'`, `'GPU'`, `'Pepper Plugin'`, etc. |
| `serviceName` | `string` (optional) | Non-empty for utility processes, e.g. `'network.mojom.NetworkService'`. |
| `name` | `string` (optional) | Human-readable process name (utility processes). |
| `creationTime` | `number` | Process creation time (ms since epoch). |
| `cpu` | `CPUUsage` | See below. |
| `cpu.percentCPUUsage` | `number` | Percentage of CPU used since last call. |
| `cpu.idleWakeupsPerSecond` | `number` | Average idle wakeups/sec (always `0` on Windows). |
| `memory` | `MemoryInfo` | See below. |
| `memory.workingSetSize` | `Integer` | Current memory in use (KB). |
| `memory.peakWorkingSetSize` | `Integer` | Max memory ever used (KB). |
| `sandboxed` | `boolean` (optional) | _macOS / Windows._ Whether the process is sandboxed. |
| `integrityLevel` | `string` (optional) | _Windows._ `'untrusted'`, `'low'`, `'medium'`, `'high'`, `'unknown'`. |

### Events

| Event | Args | Notes |
|---|---|---|
| `app.on('render-process-gone', (event, webContents, details) => …)` | `event`, `webContents`, `details: RenderProcessGoneDetails` | A renderer for any `webContents` died. |
| `app.on('child-process-gone', (event, details) => …)` | `event`, `details: Details` | A non-renderer child (GPU / utility / Pepper) died. |

`RenderProcessGoneDetails`:

| Property | Type | Values |
|---|---|---|
| `reason` | `string` | `'clean-exit'`, `'abnormal-exit'`, `'killed'`, `'crashed'`, `'oom'`, `'launch-failed'`, `'integrity-failure'`, `'memory-eviction'`. |
| `exitCode` | `Integer` | Process exit code. |

`child-process-gone` `details`:

| Property | Type | Values / Notes |
|---|---|---|
| `type` | `string` | `'Utility'`, `'Zygote'`, `'Sandbox helper'`, `'GPU'`, `'Pepper Plugin'`, `'Pepper Plugin Broker'`, `'Unknown'`. |
| `reason` | `string` | Same enum as `render-process-gone`: `'clean-exit'`, `'abnormal-exit'`, `'killed'`, `'crashed'`, `'oom'`, `'launch-failed'`, `'integrity-failure'`, `'memory-eviction'`. |
| `exitCode` | `Integer` | Process exit code. |
| `serviceName` | `string` (optional) | Utility process service name. |
| `name` | `string` (optional) | Utility process human-readable name. |

## `webContents` — crash events

| Event | Args | Notes |
|---|---|---|
| `contents.on('render-process-gone', (event, details) => …)` | `event`, `details: RenderProcessGoneDetails` | The renderer for **this** `webContents` disappeared (crashed or killed). Same `details` shape (`reason`, `exitCode`) as the `app` event. |
| `contents.on('unresponsive', () => …)` | — | The web page stopped responding. |
| `contents.on('responsive', () => …)` | — | A previously unresponsive page recovered. |

The legacy `'crashed'` event is **deprecated** — use `'render-process-gone'` and branch on `details.reason`.
