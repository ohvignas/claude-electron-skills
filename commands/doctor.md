---
description: Diagnose and fix a broken Electron app — blank window, startup crash, "require is not defined", preload not loading, app not ready.
argument-hint: [symptom or pasted error]
---

Symptom (may be empty): "$ARGUMENTS".

## Step 1 — Load diagnostics
Invoke `electron:crash-diagnostics` via the Skill tool. If the symptom points elsewhere, also invoke the matching skill:
- "require is not defined" / blank page / preload issues → `electron:process-model-ipc` + `electron:security`
- "app is not ready" / lifecycle → `electron:app-lifecycle`
- window never shows / wrong size → `electron:windows`

## Step 2 — Gather evidence (don't guess)
- Read `package.json` (`main`, scripts), `main.js`/`.ts`, preload, `index.html`.
- Check the usual footguns: missing `app.whenReady()`, wrong `main` path, `loadFile` vs `loadURL` mistakes, `nodeIntegration` expectations, missing / incorrect `preload` path, CSP blocking scripts.
- If the user pasted an error, anchor the diagnosis to it.

## Step 3 — Diagnose, then fix
State the most likely root cause and why. Apply the minimal fix. Tell the user how to confirm (`npm start`, what they should now see).

## Guardrails
- Fix the cause, not the symptom. Never disable security (`contextIsolation`, sandbox) just to make an error disappear — call it out if the user's code relies on that.
