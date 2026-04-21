# daily_stuff

Working repository for OpenClaw + Codex tasks.

## Purpose

This repository is the default coding workspace for delegated tasks coming from
Telegram via OpenClaw.

## Operational Flow

1. Task arrives in Telegram.
2. OpenClaw routes coding work to Codex.
3. Codex changes files in this repository.
4. Changes are committed and pushed here.
5. A report is written to the Obsidian vault.

## Repository Layout

- `inbox/` incoming task notes or small handoff files
- `notes/` repo-local operational notes
- `artifacts/` generated outputs that belong in git

## Working Conventions

- Use feature branches for non-trivial work when possible.
- Keep a short handoff note in `inbox/` when a task needs follow-up.
- Store reusable report templates or operating notes in `notes/`.

## Notes

- Keep the repository lightweight.
- Avoid storing secrets in git.
- Prefer small commits with clear messages.
