# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

"Matematyczna Wyprawa": a browser math game for a 9-year-old (add, subtract, multiply within 0–100). The whole app is one self-contained file, `index.html` (inline CSS and JS, no dependencies, no build step, no tests, no linter).

- Run: open `index.html` in a browser (`xdg-open index.html`).
- Syntax check the JS: `sed -n '/<script>/,/<\/script>/p' index.html | sed '1d;$d' > /tmp/chk.js && node --check /tmp/chk.js`
- **All user-facing text must be in Polish** (user requirement). Keep new strings Polish.
- Remote: private repo `mgontarek/math-game`, branch `main`. The repo-local git identity is a noreply address on purpose; don't swap in a real email.

## Architecture

Single-page app that switches between "screens" (`menu`, `setup`, `game`, `result`, `achs`) by toggling the `.hidden` class via `show(id)`. A new screen must be added to the id list in `show()`.

Flow: menu → `openSetup(op)` (choose range for `+`/`-`, times tables for `×`/`÷`; `mix` lets the player toggle which of the four operations to include via `mixOps`, at least one stays on; the range/tables rows show only when an enabled operation needs them) → `start()` → `nextQ()`/`submit()` loop → `finish()` → result.

Module-level mutable state (`mode`, `range`, `tables`, `qs`, `idx`, `score`, `streak`, …) is shared by all functions; there is no framework.

Game rules to keep consistent:
- Questions stay within 0–100 and never contain a 0, neither as an operand nor as the answer. `+`: operands ≥ 1, sum ≤ `range`; `-`: first operand ≤ `range`, result ≥ 1; `÷`: divisor from the selected `tables`, quotient 1–10, dividend = divisor × quotient (always whole numbers, no remainder); `×`: one factor from the selected `tables` (1–10), the other 1–10. For `×` the selected table is always the first operand (`4 × 7`, never `7 × 4`); for `÷` it is the divisor (`28 ÷ 4`).
- A round is `ROUNDS` (10) questions; the first-try correct answer is worth 10 points, second try 5. After two misses the answer is shown and the question goes to the `wrong` list. Max score is therefore `ROUNDS * 10`, which the perfect-game achievements compare against.

## Persistence (localStorage)

- `best_<mode>_<range>_<tables>`: per-configuration high score (see `bestKey()`), so records are not shared across difficulty settings. A `mix` with fewer than four operations appends `_<ops>` (e.g. `_+-÷`); the full mix keeps the original key.
- `mq_stats`: aggregate stats and unlocked achievements. `recordGame()` is called from `finish()`, updates the stats, and returns newly unlocked achievements.
- Achievements are declared in the `ACHS` array; each has an `ok(stats, ctx)` predicate, where `ctx` describes the game just played (`mode`, `score`, `range`, `tables`). Add new ones there only.
- Changing these key formats would orphan existing saved records, so migrate rather than rename.
