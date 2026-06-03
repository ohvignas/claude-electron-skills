---
name: distribution
description: "Use when packaging, signing, or shipping an Electron app — Electron Forge (forge.config.js, makers, publishers, make/package/publish) vs electron-builder, macOS signing (Developer ID, hardened runtime, com.apple.security.cs.allow-jit, @electron/notarize, stapling, sign→notarize→staple), Windows Authenticode / Azure Trusted Signing, Mac App Store / MAS, auto-update (autoUpdater, Squirrel, update-electron-app, setFeedURL, quitAndInstall), @electron/fuses (OnlyLoadAppFromAsar, RunAsNode). FR/EN: signer l'app, notarisation, mise à jour auto, \"app is damaged\", flipFuses, installeur."
---

# Distribution: Packaging, Signing & Updates

## Overview
Shipping turns a dev build into a signed, notarized, self-updating installer. The pipeline is: **package → make installers → flip fuses → code-sign → notarize → staple → publish → auto-update**. Electron Forge wires this end-to-end via `forge.config.js`; electron-builder is the alternative.

## When to use
- Building installers (`.dmg`, Squirrel `Setup.exe`, `.deb`, `.rpm`, `.zip`) with Forge `make` or electron-builder.
- Code-signing for macOS (Developer ID + hardened runtime + entitlements) or Windows (Authenticode / Azure Trusted Signing), then notarizing + stapling on macOS.
- Wiring auto-updates with `autoUpdater` / `update-electron-app` and a Squirrel or `update.electronjs.org` feed.
- Flipping `@electron/fuses` to harden the binary at package time.
- Submitting to the Mac App Store (MAS build, sandbox entitlements, provisioning profile).

**When NOT to use:** runtime `webPreferences`/CSP/IPC hardening → see `security`.

## Quick reference
| API / config | Purpose |
|---|---|
| `forge.config.js` → `makers` | Array of installer builders (`@electron-forge/maker-*`). |
| `forge.config.js` → `publishers` | Upload artifacts (`@electron-forge/publisher-github`). |
| `electron-forge make` / `package` / `publish` | Build installers / package only / upload. |
| `packagerConfig.osxSign` / `osxNotarize` | Forge macOS sign + notarize (`@electron/osx-sign`, `@electron/notarize`). |
| `flipFuses(require('electron'), {...})` | Toggle build-time fuses — **before** signing. |
| `require('update-electron-app')()` | Auto-update via `update.electronjs.org`. |
| `autoUpdater.setFeedURL({ url })` | Point the updater at a Squirrel feed. |
| `autoUpdater.quitAndInstall()` | Install a downloaded update on restart. |

## Example
```js
// forge.config.js — GitHub publisher + fuses; pair with update-electron-app in main.
const { FusesPlugin } = require('@electron-forge/plugin-fuses')
const { FuseV1Options, FuseVersion } = require('@electron/fuses')

module.exports = {
  packagerConfig: {
    asar: true,
    // macOS ORDER MATTERS: fuses flip (plugin below) runs first, THEN sign, THEN notarize.
    // Signing before flipping fuses would invalidate the signature.
    osxSign: {},                                  // @electron/osx-sign: Developer ID + hardened runtime
    osxNotarize: {                                // @electron/notarize → notarytool → auto-staple
      appleId: process.env.APPLE_ID,
      appleIdPassword: process.env.APPLE_ID_PASSWORD, // app-specific password
      teamId: process.env.APPLE_TEAM_ID,
    },
  },
  makers: [
    { name: '@electron-forge/maker-squirrel', config: {} }, // Windows: Setup.exe + RELEASES + .nupkg
    { name: '@electron-forge/maker-zip', platforms: ['darwin'] }, // macOS feed needs a .zip
    { name: '@electron-forge/maker-dmg' },                  // macOS drag-install image
  ],
  publishers: [
    {
      name: '@electron-forge/publisher-github',
      config: {
        repository: { owner: 'me', name: 'my-app' }, // GITHUB_TOKEN env auths the upload
        prerelease: false,
      },
    },
  ],
  plugins: [
    // Fuses run at package time, before signing — exactly where the security guarantee lives.
    new FusesPlugin({
      version: FuseVersion.V1,
      [FuseV1Options.RunAsNode]: false,            // block ELECTRON_RUN_AS_NODE
      [FuseV1Options.OnlyLoadAppFromAsar]: true,   // refuse loose app/ dirs
    }),
  ],
}
```
```js
// main.js — self-update from GitHub Releases via update.electronjs.org (macOS must be signed).
require('update-electron-app')() // polls at startup, then every 10 min; prompts on download
```

## Common mistakes
- **Signing before flipping fuses.** Fuse changes mutate the binary; flip them *before* `osxSign`, or the signature (and notarization) is invalid.
- **Unsigned macOS auto-update.** `Squirrel.Mac` requires a signed app; unsigned builds fail to update and Gatekeeper shows "app is damaged."
- **Missing hardened runtime / entitlements.** Notarization requires hardened runtime; JIT engines need `com.apple.security.cs.allow-jit`. Missing entitlements → rejection.
- **`autoUpdater` in a MAS build.** `autoUpdater` and `crashReporter` are disabled in Mac App Store builds; updates ship through the store.
- **Old Windows OV/Authenticode cert.** Since June 2023 Windows treats non-EV certs as unsigned; use an EV cert or Azure Trusted Signing.
- **Wrong feed shape.** Squirrel.Windows needs a `RELEASES` file at the feed; macOS expects JSON with a `url`.

## Reference
Full API tables: [reference.md](reference.md)
