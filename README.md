# DAIS Quiz — Omnigent demo app

A tiny, playable **trivia quiz web app**, built live on stage by a *team* of AI agents
orchestrated by Omnigent's `polly`. Kept deliberately small and light.

- **Single self-contained `index.html`** (inline CSS + JS, no build step, works offline).
- ~5 multiple-choice questions, a score, and a "play again" button.
- Databricks colours (Lava `#FF3621`, deep navy `#1B3139`).

This repo is the working directory Polly builds in: sub-agents (Claude Code / Codex / Cursor)
implement pieces in their own worktrees and cross-review each other; a human merges.

See [`TASK.md`](./TASK.md) for the exact prompt to paste into Polly.
