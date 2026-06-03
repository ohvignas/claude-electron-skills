# Contributing

Thanks for helping improve **claude-electron-skills**.

## Project layout

```
.claude-plugin/      plugin.json (manifest) + marketplace.json
commands/            slash commands — one .md per /electron:<command>
skills/<name>/       SKILL.md (when-to-use + gotchas + quick ref) + reference.md (dense API)
```

## Add a skill

1. Create `skills/<name>/SKILL.md` with YAML frontmatter (`name`, `description`)
   describing **when to use** it (this is what Claude matches on).
2. Add `skills/<name>/reference.md` with the dense API, and note the
   electronjs.org URL(s) it was derived from.
3. Add a row to the **Skills** table in `README.md`.

## Add a command

1. Create `commands/<name>.md`. Frontmatter: `description` (required) and
   `argument-hint` if it takes an argument.
2. The body is a prompt. Keep commands as **thin orchestrators**: detect the
   project context, invoke the relevant `electron:<skill>` via the Skill tool,
   then run the workflow. Don't duplicate skill content in a command.
3. Add a row to the **Commands** table in `README.md`.

## Refresh for a new Electron major

1. Re-derive the affected `reference.md` files from the latest docs.
2. Update version references (README badge, `plugin.json`, `marketplace.json`).
3. Add a `CHANGELOG.md` entry.

## Validate before opening a PR

```bash
claude plugin validate .
```
