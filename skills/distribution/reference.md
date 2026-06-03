# Distribution: Packaging, Signing & Updates — API reference (Electron 42)

Source: https://www.electronjs.org/docs/latest/tutorial/application-distribution, https://www.electronjs.org/docs/latest/tutorial/forge-overview, https://www.electronjs.org/docs/latest/tutorial/code-signing, https://www.electronjs.org/docs/latest/tutorial/mac-app-store-submission-guide, https://www.electronjs.org/docs/latest/tutorial/updates, https://www.electronjs.org/docs/latest/api/auto-updater, https://www.electronjs.org/docs/latest/tutorial/fuses (+ https://www.electronforge.io/config/makers, /config/publishers/github, https://www.electron.build) — pinned to Electron 42.

Platform tags: **(mac)** macOS, **(win)** Windows, **(linux)** Linux, **(MAS)** Mac App Store. Unmarked = all platforms.

---

## Tool: Electron Forge — `forge.config.js`

### Top-level config keys

| Key | Type | Purpose |
|---|---|---|
| `packagerConfig` | object | Passed to `@electron/packager`: `asar`, `icon`, `appBundleId`, `osxSign`, `osxNotarize`, `extraResource`, `ignore`, … |
| `rebuildConfig` | object | Options for `@electron/rebuild` (native module rebuild). |
| `makers` | array | Installer/distributable builders (see below). |
| `publishers` | array | Upload targets for `make` artifacts (see below). |
| `plugins` | array | e.g. `@electron-forge/plugin-fuses`, `plugin-webpack`, `plugin-vite`, `plugin-auto-unpack-natives`. |
| `hooks` | object | Lifecycle hooks: `generateAssets`, `prePackage`, `postPackage`, `preMake`, `postMake`. |

### CLI commands

| Command | Action |
|---|---|
| `electron-forge start` | Run the app in dev. |
| `electron-forge package` | Bundle into a platform folder (no installer). |
| `electron-forge make` | Run all matching makers → produce installers/distributables in `out/make`. |
| `electron-forge publish` | Run `make`, then upload via publishers. |

### Makers (`@electron-forge/maker-*`)

| Package | Platform | Produces |
|---|---|---|
| `@electron-forge/maker-squirrel` | (win) | `{App} Setup.exe`, `{App}-full.nupkg`, `RELEASES` (Squirrel.Windows; auto-update feed). |
| `@electron-forge/maker-zip` | (mac)(win)(linux) | `.zip`. macOS `autoUpdater`/Squirrel.Mac feeds require this. |
| `@electron-forge/maker-dmg` | (mac) | `.dmg` drag-install disk image. |
| `@electron-forge/maker-pkg` | (mac)(MAS) | `.pkg` installer; used for Mac App Store submission. |
| `@electron-forge/maker-deb` | (linux) | `.deb` (Debian/Ubuntu). |
| `@electron-forge/maker-rpm` | (linux) | `.rpm` (Fedora/RHEL). |
| `@electron-forge/maker-flatpak` | (linux) | Flatpak bundle. |
| `@electron-forge/maker-snap` | (linux) | Snap package. |
| `@electron-forge/maker-wix` | (win) | `.msi` (Windows Installer). |
| `@electron-forge/maker-appx` | (win) | `.appx` (Windows Store / MSIX). |

`maker-squirrel` inherits config from `electron-winstaller`: `name`, `authors`, `description`, `exe`, `iconUrl`, `setupIcon`, `loadingGif`, `noMsi`, `certificateFile`, `certificatePassword`, `signWithParams`.

### Publishers (`@electron-forge/publisher-*`)

| Package | Target |
|---|---|
| `@electron-forge/publisher-github` | GitHub Releases (works with `update.electronjs.org`). |
| `@electron-forge/publisher-s3` | Amazon S3 bucket. |
| `@electron-forge/publisher-gcs` | Google Cloud Storage. |
| `@electron-forge/publisher-snapcraft` | Snap Store. |
| `@electron-forge/publisher-nucleus` | Nucleus update server. |
| `@electron-forge/publisher-electron-release-server` | electron-release-server. |
| `@electron-forge/publisher-bitbucket` | Bitbucket Downloads. |

**`publisher-github` config:** `repository.owner`, `repository.name`, `prerelease` (boolean), `draft` (boolean), `tagPrefix`, `authToken` (defaults to `process.env.GITHUB_TOKEN`).

---

## Tool: electron-builder (alternative) — `build` key

| Key | Purpose |
|---|---|
| `appId` | Reverse-DNS application id (`com.example.app`). |
| `productName` | Human-readable app name. |
| `directories` | `output`, `buildResources`. |
| `files` | Glob list of files to include. |
| `mac` | `category`, `target`, `hardenedRuntime`, `entitlements`, `entitlementsInherit`, `gatekeeperAssess`, `notarize`. |
| `win` | `target`, `certificateFile`, `certificatePassword`, `signtoolOptions`, `azureSignOptions`. |
| `linux` | `target` (`AppImage`, `deb`, `rpm`, `snap`, …). |
| `nsis` | NSIS Windows installer options. |
| `dmg` | macOS `.dmg` layout. |
| `publish` | `provider`: `github` / `s3` / `generic` / `spaces`. |

**Auto-update:** electron-builder uses the separate `electron-updater` package (differential updates, staged rollouts, multiple providers) — not Electron's `autoUpdater`.

**Forge vs electron-builder (pick one):** Forge = official, plugin/maker/publisher architecture, single `forge.config.js`, wraps `@electron/packager`. electron-builder = config-driven (`build` key), `electron-updater` with differential/staged rollouts, broad target matrix. Don't run both on one project.

---

## macOS code signing & notarization

### Certificates

| Certificate | Use |
|---|---|
| **Developer ID Application** | Sign apps distributed outside the App Store (notarizable). |
| **Developer ID Installer** | Sign `.pkg` installers distributed outside the store. |
| **Apple Distribution** | Sign apps for Mac App Store **(MAS)** (re-signed by Apple after download). |
| **Apple Development** | Local testing with a provisioning profile. |
| **Mac Installer Distribution** / **3rd Party Mac Developer Installer** | Sign MAS `.pkg`. |

### Order (outside-store)

`flip fuses → sign (hardened runtime + entitlements) → notarize → staple`. Flipping fuses or modifying the bundle after signing invalidates the signature.

### Hardened-runtime entitlements (`com.apple.security.cs.*`)

| Entitlement | When needed |
|---|---|
| `com.apple.security.cs.allow-jit` | JS/Wasm JIT (Electron/Chromium need this). |
| `com.apple.security.cs.allow-unsigned-executable-memory` | Unsigned executable memory (some native deps). |
| `com.apple.security.cs.disable-library-validation` | Load unsigned/third-party libraries. |
| `com.apple.security.cs.allow-dyld-environment-variables` | Honor `DYLD_*` env vars. |

### Forge `packagerConfig` signing keys

| Key | Maps to | Notes |
|---|---|---|
| `osxSign` | `@electron/osx-sign` | `identity`, `optionsForFile`, `entitlements`, `entitlementsInherit`, `hardenedRuntime`. `{}` = sensible defaults. |
| `osxNotarize` | `@electron/notarize` | `appleId`, `appleIdPassword` (app-specific password), `teamId`; or `appleApiKey`/`appleApiKeyId`/`appleApiIssuer`; or `keychain`/`keychainProfile`. Uses `notarytool`; staples on success. |

`@electron/osx-sign` auto-applies `entitlementsInherit` to helper/child binaries. `@electron/notarize` uploads with `notarytool`; legacy `altool` is deprecated.

---

## Mac App Store (MAS) submission

| Item | Requirement |
|---|---|
| Build target | `mas` (Forge `maker-pkg` with `mas` platform). |
| Sandbox | App must run under App Sandbox. |
| Provisioning profile | Embed at `YourApp.app/Contents/embedded.provisionprofile`. |
| `Info.plist` | Must include `ElectronTeamID` = your Team ID. |
| Submission | Upload `.pkg` via **Transporter** after creating the App Store Connect record. |

**Parent entitlements** (main app): `com.apple.security.app-sandbox` (`true`), `com.apple.security.application-groups` (array of `TEAM_ID.bundle.id`).
**Child/inherit entitlements** (helpers, frameworks): `com.apple.security.app-sandbox` (`true`), `com.apple.security.inherit` (`true`).

**Disabled in MAS builds:** `autoUpdater`, `crashReporter` (and private-API access is forbidden). Updates ship through the store.

---

## Windows code signing

| Option | Notes |
|---|---|
| Authenticode (OV) | **Since June 2023 treated as unsigned** by Windows SmartScreen — avoid for new apps. |
| EV code-signing certificate | Recommended for SmartScreen reputation (hardware-token or cloud). |
| **Azure Trusted Signing** (a.k.a. Azure Artifact Signing) | Microsoft's cloud signing — cheapest CI/CD-friendly option; sign with `jsign --storetype TRUSTEDSIGNING`. |
| `@electron/windows-sign` (`windowsSign`) | `signWithParams`, `signToolPath`, `certificateFile`, `certificatePassword`, `hashes`. |
| Tools | `signtool`, `electron-winstaller` (Squirrel), `electron-wix-msi`. |

---

## Module: `autoUpdater`

Built on **Squirrel** (`Squirrel.Mac` on macOS, `Squirrel.Windows` on Windows). Emits from `require('electron').autoUpdater`.

### Methods

| Signature | Returns | Notes |
|---|---|---|
| `autoUpdater.setFeedURL(options)` | `void` | Sets feed and initializes updater. `options.url` string (required); `options.headers` Record<string,string> **(mac)**; `options.serverType` `'json'`\|`'default'` **(mac)**; `options.allowAnyVersion` boolean (Windows MSIX, allows downgrade). |
| `autoUpdater.getFeedURL()` | `string` | Current feed URL. |
| `autoUpdater.checkForUpdates()` | `void` | Asks the server; requires a prior `setFeedURL`. Downloads automatically if available. |
| `autoUpdater.quitAndInstall()` | `void` | Restart + install. Call only after `update-downloaded`. |

### Events

| Event | Callback args |
|---|---|
| `'error'` | `error` Error |
| `'checking-for-update'` | (none) |
| `'update-available'` | (none) |
| `'update-not-available'` | (none) |
| `'update-downloaded'` | `event` Event, `releaseNotes` string, `releaseName` string, `releaseDate` Date, `updateURL` string |
| `'before-quit-for-update'` | (none) — emitted after a user calls `quitAndInstall()`. |

### Platform requirements

| Platform | Requirement |
|---|---|
| **(mac)** | App **must be code-signed** (`Squirrel.Mac`). Feed returns JSON with a mandatory `url`, or `204 No Content` when up to date. |
| **(win)** | `Squirrel.Windows` or MSIX updater (auto-selected by packaging). Feed must serve a `RELEASES` file at `/RELEASES`. |
| Linux | `autoUpdater` not supported — use the distro package manager / AppImage updater. |

---

## Helper: `update-electron-app`

```js
require('update-electron-app')(options)
```

| Option | Default | Purpose |
|---|---|---|
| `repo` | derived from `package.json` `repository` | `owner/name` GitHub repo. |
| `host` | `https://update.electronjs.org` | Update service base URL. |
| `updateInterval` | `'10 minutes'` (min) | Poll cadence (string ≥ 5 min). |
| `logger` | `console` | Logger object. |
| `notifyUser` | `true` | Show the restart dialog on `update-downloaded`. |

Polls at startup then every interval; on download shows a dialog and calls `quitAndInstall` if the user accepts.

**`update.electronjs.org` requirements:** app on macOS or Windows; **public** GitHub repo; builds published to **GitHub Releases**; macOS builds **code-signed**. Compatible custom servers: Hazel, Nuts, electron-release-server, Nucleus.

---

## Module: `@electron/fuses`

```js
const { flipFuses, FuseVersion, FuseV1Options } = require('@electron/fuses')
flipFuses(require('electron'), { version: FuseVersion.V1, [FuseV1Options.RunAsNode]: false })
```

Flip **before code signing** (and before notarization) — toggling a fuse mutates the binary and invalidates any existing signature. In Forge use `@electron-forge/plugin-fuses` (`FusesPlugin`) or a `postPackage` hook. Inspect with `npx @electron/fuses read --app /path/to/app`.

| Fuse (`FuseV1Options.*`) | Default | Effect when set |
|---|---|---|
| `RunAsNode` | Enabled | Toggle `ELECTRON_RUN_AS_NODE`; disable to block plain-Node execution. |
| `EnableCookieEncryption` | Disabled | Encrypt the cookie store with OS crypto. |
| `EnableNodeOptionsEnvironmentVariable` | Enabled | Honor `NODE_OPTIONS` / `NODE_EXTRA_CA_CERTS`. |
| `EnableNodeCliInspectArguments` | Enabled | Allow `--inspect` / `--inspect-brk`. |
| `EnableEmbeddedAsarIntegrityValidation` | Disabled | Validate `app.asar` on load **(mac)(win)**. |
| `OnlyLoadAppFromAsar` | Disabled | Load app only from `app.asar` (ignore loose `app/` dirs). |
| `LoadBrowserProcessSpecificV8Snapshot` | Disabled | Use a main-process-specific V8 snapshot. |
| `GrantFileProtocolExtraPrivileges` | Enabled | Grant `file://` extra browser privileges. |
| `WasmTrapHandlers` | Enabled | Use signal handlers for Wasm memory safety. |

**Hardening recommendation:** `RunAsNode: false`, `EnableNodeOptionsEnvironmentVariable: false`, `EnableNodeCliInspectArguments: false`, `OnlyLoadAppFromAsar: true`, `EnableEmbeddedAsarIntegrityValidation: true`.
