---
description: Pre-ship review of the current Electron app — security + performance + structure + common mistakes — with a prioritized "ready to ship?" verdict.
---

## Step 1 — Load the rubrics
Invoke `electron:security` (20-point checklist) and `electron:performance` (performance checklist) via the Skill tool. Use both as review criteria.

## Step 2 — Review across dimensions
- **Security**: footguns from the security checklist (`webPreferences`, CSP, navigation, preload exposure).
- **Performance**: blocking the main process, missing lazy-require, heavy work on startup, unbounded listeners.
- **Structure**: clear main / preload / renderer split, no Node leaking into the renderer, sensible IPC surface.
- **Common mistakes**: missing macOS `window-all-closed` / `activate`, no app icon / metadata for packaging, dev-only code shipped.

## Step 3 — Verdict
Give a clear "Ship / Not yet" verdict, then a prioritized list (🔴 / 🟡 / 🔵) of what to fix before shipping, each with the file and the fix.

## Guardrails
- Read-only — report and prioritize; apply fixes only on request. Distinguish blockers from nice-to-haves.
