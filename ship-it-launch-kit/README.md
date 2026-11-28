# Ship It: Launch Copy Written From Your Actual Code

**Type:** Claude skill · **Get it:** [Agensi](https://www.agensi.io/skills/launch-copy-from-your-code) · 6.99 USD one-time

AI launch copy tends to promise features that are still TODOs and "trusted by thousands" with zero users. Ship It reads your repo first, so every feature in the copy points to the file that implements it.

## What you get

- A claims ledger: feature → evidence file → verified / README-only / planned
- Landing page, Product Hunt listing and maker comment, X thread, LinkedIn post, Reddit post, Show HN draft, 30-second demo script
- A checker for platform character limits, missing evidence, invented social proof and hype words
- Your story and quotes stay as placeholders, never made up

## Example (real test output, shortened)

Request: *"Write a LinkedIn post and a Reddit post to launch this. It's for freelance designers."*

> The copy uses 2 verified features; the checker reports no problems.
>
> **Not used, and why**
> - PDF export: the route exists, but the template only draws the word "Invoice". Don't promise it yet.
> - "Trusted by 2,000+ freelancers": in the README, but nothing backs it up. Remove it before launch.
> - Stripe payments: TODO stubs. The posts mention them as "not built yet".

## How it was tested

Two trap repos (fake social proof, README-only features, TODO payments, a fake secret key in `.env`), live runs with Claude Sonnet, and an independent review that found 4 high and 7 medium issues, all fixed. Final runs: no secret in any output, checker clean.

## Requirements

An agent that can read project files and run Python 3 (Claude Code, Cursor, Codex CLI). No network, no packages. Writes only to `launch-kit/`.
