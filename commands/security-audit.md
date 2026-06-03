---
description: Audit the current Electron app against the official 20-point security checklist and report findings with fixes, by severity.
---

## Step 1 — Load the checklist
Invoke `electron:security` via the Skill tool and use its 20-point checklist as the audit rubric.

## Step 2 — Scan the app
Read the main process, all preload scripts, `webPreferences` on every window, `index.html` / renderer for CSP, and any `setWindowOpenHandler` / `will-navigate` / `openExternal` usage. Look specifically for:
- `nodeIntegration: true`, `contextIsolation: false`, `sandbox: false`, `webSecurity: false`
- missing or weak Content-Security-Policy
- unguarded navigation / `window.open` / `shell.openExternal`
- loading remote content into a privileged renderer
- exposing `ipcRenderer` or Node APIs through the preload
- missing `@electron/fuses` hardening

## Step 3 — Report
Produce a findings table: each row = `severity` (🔴 high / 🟡 medium / 🔵 low) · `location` (file:line) · `problem` · `fix`. Order by severity. End with a short "what to fix first" summary. Offer to apply the high-severity fixes.

## Guardrails
- Read-only by default — propose fixes, apply only after the user confirms.
