# Polly task — paste this into the managed Omnigent session

> Build a short, playable trivia quiz as a single self-contained `index.html`
> (inline CSS + JS, no build step). ~5 multiple-choice questions on **data & AI
> (with a couple of fun Databricks / DAIS ones)**, one question at a time, a
> running score, and a "Play again" button. Use Databricks colours — Lava
> `#FF3621` on a deep navy `#1B3139` background. Split the work across
> sub-agents and have a different-vendor sub-agent cross-review before it's
> ready. Keep it light and fun.

## Notes for the operator
- Swap the topic freely (e.g. *Stockholm / Sweden fun facts*, *general knowledge*) —
  just change the bold phrase above.
- Keep it to ~5 questions so the fan-out + cross-review finishes on time.
- Smart routing = **Claude** (Codex routing errors). Turn it on via
  *Configure Claude → Subagent routing → Smart Routing*.
- The Session Cost Budget global policy (`ask_thresholds_usd = 0.30`) should be
  active so the approval pause fires mid-build.
