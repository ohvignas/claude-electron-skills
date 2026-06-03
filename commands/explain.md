---
description: Explain an Electron concept or a pasted error in plain language, then point to the reference skill to go deeper.
argument-hint: <concept or error, e.g. "what is a preload script?">
---

The user asked: "$ARGUMENTS".

## Step 1 — Identify the topic and load the matching skill
Map the question to the right skill and invoke it via the Skill tool as the source of truth:
- main / renderer / preload, getting started → `electron:getting-started`
- IPC, contextBridge, context isolation, sandbox → `electron:process-model-ipc`
- security, CSP, fuses, permissions → `electron:security`
- windows / views → `electron:windows`
- navigation, webContents, webview → `electron:webcontents-navigation`
- menus / tray / dialogs / notifications → `electron:native-ui`
- shell / clipboard / shortcuts / screen → `electron:system-integration`
- net / protocol / session → `electron:networking-protocol`
- crashes / tracing → `electron:crash-diagnostics`
- native modules / ABI → `electron:native-node-modules`
- packaging / signing / updates → `electron:distribution`
- testing / debugging → `electron:testing-debugging`
- app / process lifecycle → `electron:app-lifecycle`
- performance → `electron:performance`

## Step 2 — Explain
Answer in plain language, scaled to the question: what it is, why it matters, and a tiny example if helpful. If the user pasted an error, explain what it means and the typical cause.

## Step 3 — Point deeper
Tell the user which skill (and its `reference.md`) to read for the full API, and suggest the relevant command (e.g. `/electron:doctor` for a crash, `/electron:add-ipc` to implement IPC).

## Guardrails
- Teach, don't just fix. Keep it concise; don't dump the whole reference.
