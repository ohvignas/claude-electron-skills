---
description: Set up distribution for the current Electron app — choose a tool, configure code signing, notarization, and auto-updates.
---

## Step 1 — Load the skill
Invoke `electron:distribution` via the Skill tool and follow it for tooling, signing, notarization, `autoUpdater`, and packaging fuses.

## Step 2 — Choose the tooling
Ask the user (default: Electron Forge for new apps):
- Electron Forge, or electron-builder?
- Target platforms: macOS, Windows, Linux (any combination)?
- Do they have signing identities yet (Apple Developer cert / Windows code-signing cert)?

## Step 3 — Configure
Based on the answers:
- Install and configure the chosen tool (config file + `package.json` scripts).
- Wire **code signing** for the chosen platforms (mac: hardened runtime + notarization; win: signtool / cert).
- If they want updates, wire `autoUpdater` against an update feed and explain the hosting options.
- Apply packaging **fuses** (`@electron/fuses`) for a hardened build.

## Step 4 — Build
Give the exact build command and what artifacts to expect. Note that signing / notarization can fail without valid certs — tell them what's needed.

## Guardrails
- Never commit signing secrets — use env vars / CI secrets. Call this out explicitly.
- Don't disable security fuses to make packaging easier.
