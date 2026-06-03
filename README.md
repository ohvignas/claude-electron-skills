# ⚡ claude-electron-skills

> Reference-first **Electron 42** skills **+ workflow commands** for Claude Code. Build and ship desktop apps without guessing.

![version](https://img.shields.io/badge/version-0.2.0-blue)
![license](https://img.shields.io/badge/license-MIT-green)
![Electron](https://img.shields.io/badge/Electron-42-47848F?logo=electron&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude%20Code-plugin-D97757)
![skills](https://img.shields.io/badge/skills-14-blue)
![commands](https://img.shields.io/badge/commands-8-blue)

14 judgment-first reference skills mapped from the official
[electronjs.org](https://www.electronjs.org/docs/latest) docs, plus 8 slash
commands that turn those skills into real workflows — scaffold an app, add IPC,
add a feature in plain language, debug a broken app, audit security, review
before shipping, and package for distribution.

<!-- TODO: add a GIF/asciinema of `/electron:create-app` here -->

## Quick start

```bash
# Add this repo as a marketplace, then install the plugin
claude plugin marketplace add ohvignas/claude-electron-skills
claude plugin install electron@claude-electron-skills
```

Then type `/electron:create-app` in Claude Code — or just ask an Electron
question and the right skill is auto-discovered.

Prefer to try before installing:
```bash
claude --plugin-dir ./claude-electron-skills
```

## Commands (`/electron:<command>`)

| Command | What it does | Skills it uses |
|---|---|---|
| `create-app [name]` | Wizard → scaffolds a secure-by-default runnable app (main/preload/renderer), then installs & runs it | `getting-started` · `security` · `process-model-ipc` |
| `add-ipc <desc>` | Generates a safe end-to-end IPC channel (contextBridge → `ipcMain.handle` → renderer call) | `process-model-ipc` |
| `add-feature <desc>` | Plain-language feature ("add a tray", "settings window", "notifications") routed to the right skill and wired in | `native-ui` · `system-integration` · `windows` · `networking-protocol` |
| `doctor [symptom]` | Diagnoses & fixes blank window, crashes, `require is not defined`, preload not loading | `crash-diagnostics` + targeted skill |
| `security-audit` | Runs the official 20-point checklist on your app, reports findings by severity | `security` |
| `review` | Pre-ship review: security + performance + structure + common mistakes, with a ship/no-ship verdict | `security` · `performance` |
| `package` | Sets up distribution: Forge vs electron-builder, code signing, notarization, auto-updates | `distribution` |
| `explain <topic>` | Explains an Electron concept or pasted error in plain language, points to the reference skill | routes to the relevant skill |

## Skills (`/electron:<skill>`)

| Skill | Covers |
|---|---|
| `getting-started` | Intro, why Electron, quick start, the tutorial chain, a minimal runnable app |
| `process-model-ipc` | Process model, context isolation, sandbox, IPC (`invoke`/`handle`/`send`/`on`), MessagePorts, `contextBridge` |
| `security` | The 20-point security checklist, CSP, `webPreferences`, `@electron/fuses`, permission handlers, `openExternal` |
| `performance` | Performance checklist, lazy-require, never blocking the main process, V8 snapshots |
| `app-lifecycle` | `app`, `process`, command-line switches, environment variables |
| `windows` | `BaseWindow`, `BrowserWindow`, `WebContentsView`, `BrowserView`, `View`, window options |
| `webcontents-navigation` | `webContents`, `webFrame`/`webFrameMain`, navigation guards, `setWindowOpenHandler`, `<webview>`, `window.open` |
| `native-ui` | `Menu`, `MenuItem`, `Tray`, `dialog`, `Notification`, `nativeImage`, `nativeTheme`/dark mode, `TouchBar` |
| `system-integration` | `shell`, `clipboard`, `globalShortcut`, `powerMonitor`, `screen`, `systemPreferences`, `desktopCapturer`, `safeStorage` |
| `networking-protocol` | `net`, `netLog`, `protocol` (custom schemes), `session` (cookies/proxy/permissions/cache) |
| `crash-diagnostics` | `crashReporter`, `contentTracing`, process metrics |
| `native-node-modules` | Native modules, ABI (`NODE_MODULE_VERSION`), `@electron/rebuild`, `asar.unpacked` |
| `distribution` | Forge, electron-builder, code signing (mac/win), notarization, Mac App Store, `autoUpdater`, packaging fuses |
| `testing-debugging` | Automated testing (Playwright/WebDriver/Selenium), debugging, DevTools, headless CI, REPL |

## Why

- **Reference-first** — every skill is mapped from the official docs, with a dense
  `reference.md` per domain noting its electronjs.org source URL.
- **Judgment-first** — each skill leads with *when to use* and *gotchas*, not just API dumps.
- **Vibecoding-friendly** — the commands let you describe what you want and get
  working, secure code, and unblock you when something breaks.
- **Pinned to Electron 42** (stable v42.3.2). On a new major, refresh the
  `reference.md` files and bump `version`.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for how to add a skill, add a command, or
refresh the references on a new Electron release.

## License

[MIT](LICENSE) © Antoine Vigneau
