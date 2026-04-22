# Using this repo with Cursor

This project includes a committed Cursor rule so the persona-routing layer applies automatically when you work in this repository.

## In this repository

1. Open the folder in Cursor.
2. The rule at `.cursor/rules/elite-principles.mdc` is committed with `alwaysApply: true`, so you do not need extra installation steps.
3. In Cursor, you can confirm it under Settings → Rules, where `elite-principles` should appear.

## Use the same setup in another project

Cursor (recommended): copy `.cursor/rules/elite-principles.mdc` into that project's `.cursor/rules/` directory.

If you want the same human-readable setup notes alongside it, copy this `CURSOR.md` file too.

If you prefer a simple root instruction file for Claude Code instead, use `CLAUDE.md`.

## Claude Code vs Cursor

- Claude Code: install via the plugin marketplace or use `CLAUDE.md` for a per-project setup.
- Cursor: use `.cursor/rules/elite-principles.mdc`; Cursor does not use `.claude-plugin/` directly.

## For contributors

When you change the routing logic, keep `CLAUDE.md`, `CURSOR.md`, and `.cursor/rules/elite-principles.mdc` in sync.
