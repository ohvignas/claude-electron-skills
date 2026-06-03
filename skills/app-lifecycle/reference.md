# App Lifecycle & Process — API reference (Electron 42)

Source: https://www.electronjs.org/docs/latest/api/app, https://www.electronjs.org/docs/latest/api/process, https://www.electronjs.org/docs/latest/api/command-line-switches, https://www.electronjs.org/docs/latest/api/environment-variables — pinned to Electron 42.

Platform tags: **(mac)** macOS-only, **(win)** Windows-only, **(linux)** Linux-only, **(MAS)** Mac App Store. Unmarked = all platforms.

---

## Module: `app`

### Lifecycle & control methods

| Signature | Returns | Notes |
|---|---|---|
| `app.isReady()` | `boolean` | `true` once Electron has finished initializing. |
| `app.whenReady()` | `Promise<void>` | Resolves on `ready`; preferred entry point for creating windows. |
| `app.quit()` | `void` | Tries to close all windows; emits `before-quit` → `will-quit` → `quit` (cancelable). |
| `app.exit([exitCode])` | `void` | Immediate exit (default `0`); **skips** `before-quit`/`will-quit`. |
| `app.relaunch([options])` | `void` | `options.args` `string[]`, `options.execPath` `string`. Must still call `quit()`/`exit()`. |
| `app.focus([options])` | `void` | `options.steal` boolean **(mac)**. |
| `app.isActive()` **(mac)** | `boolean` | App is the focused/active app. |
| `app.hide()` / `app.show()` / `app.isHidden()` **(mac)** | `void` / `void` / `boolean` | Hide/show all windows without minimizing. |
| `app.disableHardwareAcceleration()` | `void` | Call **before** ready. |
| `app.isHardwareAccelerationEnabled()` | `boolean` | Reliable only after `gpu-info-update`. |
| `app.disableDomainBlockingFor3DAPIs()` | `void` | Call before ready. |
| `app.enableSandbox()` | `void` | Forces all renderers sandboxed; before ready. |

### Paths & metadata

| Signature | Returns | Notes |
|---|---|---|
| `app.getAppPath()` | `string` | App directory (inside `app.asar` when packaged) — read-only. |
| `app.getPath(name)` | `string` | Throws on invalid `name`. See valid names below. |
| `app.setPath(name, path)` | `void` | Override a `getPath` name; path must exist/be creatable. |
| `app.setAppLogsPath([path])` | `void` | Default `~/Library/Logs/AppName` (mac), `userData` (win/linux). |
| `app.getFileIcon(path[, options])` | `Promise<NativeImage>` | `options.size`: `small`/`normal`/`large`. |
| `app.getVersion()` | `string` | From package.json / bundle. |
| `app.getName()` / `app.setName(name)` | `string` / `void` | `app.name` property is preferred. |
| `app.getLocale()` | `string` | Chromium locale; call after `ready`. |
| `app.getLocaleCountryCode()` | `string` | ISO 3166 two-letter; `''` if unknown. |
| `app.getSystemLocale()` | `string` | OS locale; call after `ready`. |
| `app.getPreferredSystemLanguages()` | `string[]` | Most→least preferred. |

**Valid `app.getPath(name)` names:** `home`, `appData`, `assets` **(win/linux)**, `userData`, `sessionData`, `temp`, `exe`, `module`, `desktop`, `documents`, `downloads`, `music`, `pictures`, `videos`, `recent` **(win)**, `logs`, `crashDumps`.

### Single-instance lock

| Signature | Returns | Notes |
|---|---|---|
| `app.requestSingleInstanceLock([additionalData])` | `boolean` | `true` = primary instance (holds lock); `false` = a second instance (should `quit()`). `additionalData` is a JSON object forwarded to `second-instance`. |
| `app.hasSingleInstanceLock()` | `boolean` | Whether this process currently holds the lock. |
| `app.releaseSingleInstanceLock()` | `void` | Release the lock; allows other instances to become primary. |

### Recent documents & protocols

| Signature | Returns | Notes |
|---|---|---|
| `app.addRecentDocument(path)` **(mac/win)** | `void` | Add to OS recent list. |
| `app.clearRecentDocuments()` **(mac/win)** | `void` | — |
| `app.getRecentDocuments()` **(mac/win)** | `string[]` | — |
| `app.setAsDefaultProtocolClient(protocol[, path, args])` | `boolean` | macOS: protocol must be in `CFBundleURLTypes`. |
| `app.removeAsDefaultProtocolClient(protocol[, path, args])` **(mac/win)** | `boolean` | — |
| `app.isDefaultProtocolClient(protocol[, path, args])` | `boolean` | — |
| `app.getApplicationNameForProtocol(url)` | `string` | Full URL incl. `://`. |
| `app.getApplicationInfoForProtocol(url)` | `Promise<{icon,path,name}>` | — |

### Login items / startup, Jump List, dock, badges

| Signature | Returns | Notes |
|---|---|---|
| `app.setLoginItemSettings(settings)` **(mac/win)** | `void` | See settings fields below. |
| `app.getLoginItemSettings([options])` **(mac/win)** | `Object` | Returns `openAtLogin`, `status` (mac), `executableWillLaunchAtLogin`/`launchItems` (win), etc. |
| `app.setUserTasks(tasks)` **(win)** | `boolean` | Windows Jump List "Tasks" category; `tasks` = `Task[]`. |
| `app.getJumpListSettings()` **(win)** | `{minItems, removedItems}` | — |
| `app.setJumpList(categories)` **(win)** | `string` | `ok`/`error`/`invalidSeparatorError`/`fileTypeRegistrationError`/`customCategoryAccessDeniedError`; `null` restores default. Max description 260 chars. |
| `app.setAppUserModelId(id)` **(win)** | `void` | AppUserModelID. |
| `app.setBadgeCount([count])` **(mac/linux)** | `boolean` | `0` hides; mac dock (needs notification permission), linux Unity launcher only. |
| `app.getBadgeCount()` **(mac/linux)** | `Integer` | — |
| `app.isUnityRunning()` **(linux)** | `boolean` | — |
| `app.setActivationPolicy(policy)` **(mac)** | `void` | `regular`/`accessory`/`prohibited`. |
| `app.isInApplicationsFolder()` **(mac)** | `boolean` | — |
| `app.moveToApplicationsFolder([options])` **(mac)** | `boolean` | — |

**`setLoginItemSettings(settings)` fields:** `openAtLogin` boolean · `openAsHidden` boolean *(mac, deprecated)* · `type` `mainAppService`/`agentService`/`daemonService`/`loginItemService` *(mac 13+)* · `serviceName` string *(mac 13+, required if `type` non-default)* · `path` string *(win, default `process.execPath`)* · `args` string[] *(win)* · `enabled` boolean *(win, default true)* · `name` string *(win, registry value name, default AppUserModelId)*.

**`getLoginItemSettings([options])` options:** `type` *(mac 13+)* · `serviceName` *(mac 13+)* · `path`/`args` *(win)*. Result includes `openAtLogin`, `wasOpenedAtLogin` *(mac)*, `status` *(mac: `not-registered`/`enabled`/`requires-approval`/`not-found`)*, `executableWillLaunchAtLogin` *(win)*, `launchItems` *(win)*.

**`Task` object (for `setUserTasks`):** `program` string · `arguments` string · `title` string · `description` string · `iconPath` string · `iconIndex` Integer.

### Metrics, GPU, accessibility, misc

| Signature | Returns | Notes |
|---|---|---|
| `app.getAppMetrics()` | `ProcessMetric[]` | Memory/CPU per app process. |
| `app.getGPUFeatureStatus()` | `GPUFeatureStatus` | From `chrome://gpu`; reliable after `gpu-info-update`. |
| `app.getGPUInfo(infoType)` | `Promise<unknown>` | `basic` or `complete`. |
| `app.isAccessibilitySupportEnabled()` **(mac/win)** | `boolean` | — |
| `app.setAccessibilitySupportEnabled(enabled)` **(mac/win)** | `void` | After `ready`; impacts performance. |
| `app.showAboutPanel()` | `void` | — |
| `app.setAboutPanelOptions(options)` | `void` | `applicationName`, `applicationVersion`, `copyright`, `version` (mac), `credits`, `iconPath`, … |
| `app.showEmojiPanel()` **(mac/win)** | `void` | — |
| `app.setProxy(config)` | `Promise<void>` | After ready. |
| `app.resolveProxy(url)` | `Promise<string>` | — |
| `app.configureHostResolver(options)` | `void` | DoH / built-in resolver; after `ready`. |

### Events

| Event | Args | Notes |
|---|---|---|
| `will-finish-launching` | — | Early startup; mac `applicationWillFinishLaunching`. |
| `ready` | `event`, `launchInfo` | Fired once when init completes. |
| `window-all-closed` | — | Default behavior **quits** unless subscribed; keep alive on macOS. |
| `before-quit` | `event` | `event.preventDefault()` aborts shutdown. |
| `will-quit` | `event` | After windows close, before termination. |
| `quit` | `event`, `exitCode` | Final. |
| `activate` **(mac)** | `event`, `hasVisibleWindows` | Dock click / relaunch. |
| `did-become-active` / `did-resign-active` **(mac)** | `event` | Focus changes. |
| `open-file` **(mac)** | `event`, `path` | `preventDefault()` to handle. |
| `open-url` **(mac)** | `event`, `url` | Protocol activation. |
| `second-instance` | `event`, `argv`, `workingDirectory`, `additionalData` | Fires in primary when a duplicate launches. |
| `browser-window-created` | `event`, `window` | — |
| `web-contents-created` | `event`, `webContents` | — |
| `certificate-error` | `event`, `webContents`, `url`, `error`, `certificate`, `callback`, `isMainFrame` | `preventDefault()` + `callback(true)` to trust. |
| `login` | `event`, `webContents`, `authenticationResponseDetails`, `authInfo`, `callback` | HTTP basic/NTLM auth. |
| `render-process-gone` | `event`, `webContents`, `details` | Renderer crash. |
| `child-process-gone` | `event`, `details` | Non-renderer child crash (GPU/Utility/…). |
| `accessibility-support-changed` **(mac/win)** | `event`, `accessibilitySupportEnabled` | — |
| `session-created` | `session` | — |

### Properties

| Property | Type | Notes |
|---|---|---|
| `app.isPackaged` | `boolean` (readonly) | Dev vs production. |
| `app.name` | `string` | From package.json `name`; prefer `productName` for display. |
| `app.commandLine` | `CommandLine` (readonly) | Manipulate Chromium switches (see below). |
| `app.dock` **(mac)** | `Dock \| undefined` (readonly) | macOS dock actions. |
| `app.applicationMenu` | `Menu \| null` | Get/set the app menu. |
| `app.badgeCount` **(mac/linux)** | `Integer` | `0` hides. |
| `app.accessibilitySupportEnabled` **(mac/win)** | `boolean` | Set after `ready`. |
| `app.userAgentFallback` | `string` | Global UA fallback; set early. |
| `app.runningUnderARM64Translation` **(mac/win)** | `boolean` (readonly) | Rosetta / WOW. |

### `app.commandLine` (Chromium switches)

| Signature | Returns | Notes |
|---|---|---|
| `app.commandLine.appendSwitch(switch[, value])` | `void` | Register a switch — **before** `ready`. |
| `app.commandLine.appendArgument(value)` | `void` | Append a raw argument. |
| `app.commandLine.hasSwitch(switch)` | `boolean` | — |
| `app.commandLine.getSwitchValue(switch)` | `string` | — |
| `app.commandLine.removeSwitch(switch)` | `void` | — |

---

## Module: `process` (Electron additions)

### Properties

| Property | Type | Notes |
|---|---|---|
| `process.type` | `string` (readonly) | One of `browser` (main), `renderer`, `service-worker`, `worker`, `utility`. |
| `process.versions.electron` | `string` (readonly) | Electron version. |
| `process.versions.chrome` | `string` (readonly) | Chromium version. |
| `process.versions.modules` | `string` (readonly) | Node ABI / `NODE_MODULE_VERSION` (native-module compatibility). |
| `process.resourcesPath` | `string` (readonly) | Path to the resources dir — read-only. |
| `process.defaultApp` | `boolean` (readonly) | App started as an argument to the default Electron binary (i.e. dev). |
| `process.isMainFrame` | `boolean` (readonly) | Renderer: this is the main frame. |
| `process.mas` | `boolean` (readonly) | Mac App Store build (else undefined). |
| `process.windowsStore` | `boolean` (readonly) | Running as MSIX package. |
| `process.sandboxed` | `boolean` (readonly) | Renderer is sandboxed. |
| `process.contextIsolated` | `boolean` (readonly) | `contextIsolation` enabled in this renderer. |
| `process.contextId` | `string` (readonly, optional) | Globally-unique JS context id (renderer). |
| `process.parentPort` | `ParentPort \| null` | Set in a `UtilityProcess`. |
| `process.noAsar` | `boolean` | Toggle ASAR support in Node builtins. |
| `process.noDeprecation` | `boolean` | Silence deprecation warnings. |
| `process.throwDeprecation` | `boolean` | Throw on deprecation. |
| `process.traceDeprecation` | `boolean` | Stack traces for deprecations. |
| `process.traceProcessWarnings` | `boolean` | Stack traces for process warnings. |

### Methods

| Signature | Returns | Notes |
|---|---|---|
| `process.getCreationTime()` | `number \| null` | ms since epoch, or `null`. |
| `process.getHeapStatistics()` | `Object` | V8 heap stats (KB). |
| `process.getBlinkMemoryInfo()` | `Object` | Blink memory (KB). |
| `process.getProcessMemoryInfo()` | `Promise<Object>` | This process's memory. |
| `process.getSystemMemoryInfo()` | `Object` | System-wide memory. |
| `process.getSystemVersion()` | `string` | OS version. |
| `process.takeHeapSnapshot(filePath)` | `boolean` | Write V8 heap snapshot. |
| `process.crash()` | `void` | Crash the main thread (testing). |
| `process.hang()` | `void` | Hang the main thread (testing). |
| `process.setFdLimit(maxDescriptors)` **(mac/linux)** | `void` | **Not** available in sandboxed renderers. |

### Events

| Event | Notes |
|---|---|
| `loaded` | Internal init script loaded, before the page/main script runs. |

---

## Key command-line switches

Register via `app.commandLine.appendSwitch('name'[, 'value'])` **before** `ready`.

| Switch | Value | Purpose |
|---|---|---|
| `--auth-server-whitelist` | comma URLs (wildcards) | Integrated auth servers. |
| `--auth-negotiate-delegate-whitelist` | comma URLs | Credential delegation servers. |
| `--disable-ntlm-v2` | — | Disable NTLM v2 (POSIX). |
| `--disable-http-cache` | — | No HTTP disk cache. |
| `--disable-http2` | — | Disable HTTP/2 & SPDY/3.1. |
| `--disable-renderer-backgrounding` | — | Don't deprioritize hidden renderers. |
| `--disk-cache-size` | bytes | Cap disk cache. |
| `--enable-logging[=file]` | optional file | Chromium logs to stderr/file. |
| `--host-rules` | rule list | Map hostnames (deprecated). |
| `--host-resolver-rules` | rule list | Override host resolution (e.g. `MAP * 127.0.0.1`). |
| `--ignore-certificate-errors` | — | Bypass cert validation (insecure). |
| `--ignore-connections-limit` | comma domains | Remove per-domain connection limit. |
| `--js-flags` | V8 flags | Pass flags to V8 (e.g. `--max-old-space-size`). |
| `--lang` | language code | Override locale. |
| `--log-file` | path | Log destination (with `--enable-logging`). |
| `--log-net-log` | path | Save net-log events. |
| `--no-proxy-server` | — | Direct connections only. |
| `--no-sandbox` | — | Disable Chromium sandbox (avoid). |
| `--proxy-bypass-list` | `;`-separated hosts | Hosts that skip the proxy. |
| `--proxy-pac-url` | URL | PAC script. |
| `--proxy-server` | `address:port` | Proxy server. |
| `--remote-debugging-port` | port | DevTools protocol / debugging. |
| `--v` | integer | V-logging verbosity. |
| `--vmodule` | `module=level` | Per-module verbosity. |
| `--force_high_performance_gpu` | — | Prefer discrete GPU. |
| `--force_low_power_gpu` | — | Prefer integrated GPU. |
| `--xdg-portal-required-version` | version | Min XDG portal version (Linux). |

---

## Key environment variables

| Variable | Category | Notes |
|---|---|---|
| `ELECTRON_RUN_AS_NODE` | Production | Start the process as a plain Node.js process. Ignored if the `runAsNode` fuse is disabled. |
| `ELECTRON_NO_ASAR` | Production | Disable ASAR (only in forked/spawned children with `ELECTRON_RUN_AS_NODE`). |
| `NODE_OPTIONS` | Production | Subset of Node options; restricted in packaged apps (only `--max-http-header-size`, `--http-parser`). Ignored if `nodeOptions` fuse disabled. |
| `NODE_EXTRA_CA_CERTS` | Production | Extra CA certs; ignored if `nodeOptions` fuse disabled. |
| `GOOGLE_API_KEY` | Production | Required for geolocation; set in main before opening windows. |
| `ELECTRON_NO_ATTACH_CONSOLE` **(win)** | Production | Don't attach to current console session. |
| `ELECTRON_FORCE_WINDOW_MENU_BAR` **(linux)** | Production | Don't use the global menu bar. |
| `ELECTRON_TRASH` **(linux)** | Production | Trash impl: `gvfs-trash`/`trash-cli`/`kioclient5`/`kioclient` (default `gio`). |
| `ELECTRON_ENABLE_LOGGING` | Development | Print Chromium internal logging (≈ `--enable-logging`). |
| `ELECTRON_LOG_FILE` | Development | Log file destination (≈ `--log-file`). |
| `ELECTRON_DEBUG_NOTIFICATIONS` | Development | Extra `Notification` lifecycle logs (macOS). |
| `ELECTRON_ENABLE_STACK_DUMPING` | Development | Print stack trace on crash (no-op if `crashReporter` active). |
| `ELECTRON_DEFAULT_ERROR_MODE` **(win)** | Development | Show Windows crash dialog (no-op if `crashReporter` active). |
| `ELECTRON_OVERRIDE_DIST_PATH` | Development | Use a custom build for the `electron` command. |
| `ELECTRON_SKIP_BINARY_DOWNLOAD` | Development | Skip binary download on install. |
