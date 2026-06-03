---
description: Scaffold a new, secure-by-default Electron app (main + preload + renderer) via a short wizard, then install and run it.
argument-hint: [app-name]
---

You are scaffolding a brand-new Electron application for the user. The app name is "$ARGUMENTS" (if empty, ask for one or default to `my-electron-app`).

## Step 1 — Load the authoritative skills
Invoke these skills now (in order) via the Skill tool and follow their guidance — do NOT scaffold from memory:
1. `electron:getting-started` — the minimal runnable skeleton (`package.json` `main`, `app.whenReady()`, `BrowserWindow`, `loadFile`, preload wiring).
2. `electron:security` — secure defaults that MUST be applied: `contextIsolation: true`, `sandbox: true`, NO `nodeIntegration`, a Content-Security-Policy, and a safe `setWindowOpenHandler`.
3. `electron:process-model-ipc` — how to bridge main↔renderer with `contextBridge` + `ipcMain.handle`.

## Step 2 — Ask the wizard (one message, 3 quick choices)
Ask the user, defaulting smartly if they don't care:
- Language: TypeScript or JavaScript? (default: JavaScript)
- Renderer: vanilla HTML/CSS/JS, or React? (default: vanilla)
- Windows: single window, or multi-window? (default: single)

## Step 3 — Scaffold
Create the project in the current directory (or `./$ARGUMENTS` if not already inside an empty project folder). Produce a runnable skeleton reflecting the wizard answers and the security defaults above:
- `package.json` with `"main"` and `"scripts": { "start": "electron ." }`
- `main.js` (or `.ts`) — create the `BrowserWindow` with secure `webPreferences`, load the renderer, handle `window-all-closed` / `activate` for macOS.
- `preload.js` — expose a minimal, namespaced API via `contextBridge`.
- `index.html` — include a strict CSP `<meta>` tag.
- Renderer entry per the chosen stack.

## Step 4 — Install & run
- Run `npm install` (add `electron` as a devDependency if absent).
- Tell the user to run `npm start`, and what they should see.

## Guardrails
- Never set `nodeIntegration: true` or `contextIsolation: false`.
- Keep the skeleton minimal — no features the user didn't ask for (YAGNI).
- If a `package.json` with conflicting config already exists, stop and ask before overwriting.
