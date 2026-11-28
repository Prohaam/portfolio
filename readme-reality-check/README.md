# README Reality Check: Does Your README Match Your Code?

**Type:** Claude skill · **Get it:** free on [Agensi](https://www.agensi.io/creators/proham) as "README vs Code Checker" · **Source:** [open source on GitHub](https://github.com/Prohaam/readme-reality-check) (MIT)

READMEs drift: features that were never finished, a setup command that was renamed, an env var nobody documented. This skill reads your README and your code side by side.

## What it checks

- Every claim marked true / partly / planned / not found / unproven, with file:line evidence
- Broken local links and images, setup commands that don't exist
- Env vars the code needs but the README never mentions
- License mismatches and undocumented CLI commands
- A report with exact text replacements; the README is only edited if you ask

## How it was tested

Trap projects (broken image and link, a missing `npm run seed`, `DATABASE_URL` documented while the code reads `SUPABASE_*`, Apache in the README vs MIT in `package.json`), live runs with Claude Sonnet, and an independent review (6 high, 8 medium issues, all fixed).

Example result on a trap repo: 7 claims checked (0 true, 3 partly, 2 planned, 1 not found, 1 unproven), all 6 mechanical issues found, README left untouched.

## Requirements

An agent that can read project files and run Python 3. No network. Never opens `.env` files.
