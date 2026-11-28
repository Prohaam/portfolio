# Chrome Web Store Prep From Your Code

**Type:** Claude skill · **Get it:** [Agensi](https://www.agensi.io/skills/chrome-web-store-prep-from-your-code) · 9.99 USD one-time

Chrome Web Store reviewers compare what you declare with what your code does. Unused permissions, a CDN script or a forgotten analytics ping are common reasons for rejection.

## What it does

- Every permission and host pattern: keep / remove / narrow / make optional, with file:line evidence
- Paste-ready permission justifications, single-purpose text, remote-code answer and all privacy data categories
- Catches remote code and undeclared data handling before review
- Store listing: name, summary, description, screenshot list
- A checker for limits, missing justifications and privacy answers that contradict the code

It prepares your submission; Google's reviewers make the final call.

## How it was tested

Two trap extensions (unused `tabs` and `notifications`, `<all_urls>`, a CDN script, an analytics ping, a stale build folder). Live runs removed the unused permissions, narrowed hosts and caught the remote code. An independent review found 6 high and 9 medium issues, all fixed. Final runs passed the checker on the first try.

## Requirements

An agent that can read your extension folder and run Python 3. Works with plain, Vite/webpack, WXT and Plasmo builds. No network. Writes only to `store-listing/`.
