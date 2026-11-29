# learning-log

My DevOps learning log. One file per week. This is evidence, not a diary:
what I built, what broke, and what I can explain without looking it up.

## Current phase

Phase 0 — Foundations: Linux, Git, Bash, Python tooling.

## Layout

- `diagnostic.md` — the Week 1 baseline.
- `weeks/` — one file per week, plus `_template.md`.
- `scripts/` — small scripts I build, break, and fix.

## How this repo works

- One branch per week: `week/01`, `week/02`, ...
- Open a PR, read your own diff, merge it. That is Git practice, not ceremony.
- Every week ends with something runnable in `scripts/` or a linked commit in another repo.
- `diagnostic.md` is the baseline. Never edit it later; add a re-test instead.
- Old weekly files are append-only. If I was wrong, add a correction with a date.

## Weeks

| Week | Dates | Outcome | Log |
|------|-------|---------|-----|
| 01 | 2026-11-30 → 2026-12-06 | Baseline diagnostic + lab setup | [week 01](weeks/2026-11-30.md) |

## Rules

- Copy error messages verbatim. Paraphrasing them destroys the lesson.
- If I can't explain it in three sentences, it goes under "Still fuzzy".
- No tutorial copy-paste. Only commands I actually ran.
- A week with no bugs logged means I played it too safe.
- No personal info, school names, or secrets in this repo.
