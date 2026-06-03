---
description: Add a safe, end-to-end IPC channel (preload contextBridge → ipcMain.handle → renderer call) to the current Electron app.
argument-hint: <what the channel should do, e.g. "read a file the user picks">
---

The user wants a new IPC channel: "$ARGUMENTS".

## Step 1 — Load the skill
Invoke `electron:process-model-ipc` via the Skill tool and follow its `invoke`/`handle` pattern. Do not improvise the IPC shape from memory.

## Step 2 — Detect the project
Locate `main.js`/`main.ts`, the preload script (from `webPreferences.preload`), and the renderer code. If you can't find a preload script, tell the user and offer to wire one with secure `webPreferences`.

## Step 3 — Generate the channel end-to-end
Pick a clear channel name from the request. Implement all three sides:
1. **Main**: `ipcMain.handle('<channel>', async (event, ...args) => { ... })` with input validation.
2. **Preload**: expose a single function via `contextBridge.exposeInMainWorld`, calling `ipcRenderer.invoke('<channel>', ...)`. Never expose `ipcRenderer` directly.
3. **Renderer**: show the call site (`await window.api.<fn>(...)`).

## Guardrails
- Prefer `invoke`/`handle` (two-way) unless the request is clearly fire-and-forget (`send`/`on`).
- Validate / whitelist all arguments crossing the boundary.
- Never expose Node primitives or the raw `ipcRenderer` to the renderer.
