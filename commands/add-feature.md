---
description: Add an Electron capability described in plain language (tray, settings window, notifications, global shortcut, deep links, etc.) by routing to the right skill and wiring the code.
argument-hint: <feature in plain language, e.g. "add a system tray with a quit menu">
---

The user wants to add: "$ARGUMENTS".

## Step 1 — Route to the right skill
Map the request to the correct skill, then invoke it via the Skill tool before writing code:
- Tray, menus, dialogs, notifications, native theme / dark mode, TouchBar → `electron:native-ui`
- Global shortcuts, clipboard, `shell.openExternal`, power monitor, screen, `safeStorage`, `desktopCapturer` → `electron:system-integration`
- New windows / views, window options / behaviour → `electron:windows`
- Custom protocols / deep links, `net` requests, sessions / cookies / proxy → `electron:networking-protocol`
If the request spans several, invoke each relevant skill.

## Step 2 — Detect the project
Find `main.js`/`main.ts`, preload, renderer. Confirm it's an Electron app before editing.

## Step 3 — Wire the feature
Implement the feature following the skill's guidance and the app's existing patterns. Touch the main process and/or preload as needed; keep any renderer exposure behind `contextBridge`.

## Guardrails
- Respect existing security settings — never weaken `webPreferences` to make a feature work.
- Add only what was asked (YAGNI). Show the user how to try it.
