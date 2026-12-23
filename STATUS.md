# STATUS: raditail

> Working state for agents. Read at the start of every session, update before you finish (session protocol: `../../../../../AGENTS.md`). Lifecycle and deployment facts (track, live URL, host, published version) live in `../../../../STATUS.md`, row **raditail**. Durable rules live in `AGENTS.md`.

_Last updated: 2026-12-23 by Claude (Claude Code)_

## Snapshot

| Field         | Value                                            |
| :------------ | :----------------------------------------------- |
| Stage         | Live                                             |
| Version       | 0.3.0 (source: `packages/raditail/package.json`) |
| Branch        | main                                             |
| Lifecycle row | `../../../../STATUS.md` → raditail               |

## Current focus

- None set yet. Take it from Arif's request and record it here.

## In progress

- None recorded.

## Waiting on Arif

- None recorded.

## Next up

- [ ] Optional: move Storybook hosting from Render to Cloudflare Pages or GitHub Pages (ask first).

## Known issues

- `git status` shows an untracked `.claude/` folder. Decide whether to commit or gitignore it.

## Session log

### 2026-12-23 · Claude (Claude Code) · Dependabot config

- Changed: added `.github/dependabot.yml` (weekly npm, monthly GitHub Actions, minor and patch updates grouped).
- Verified: YAML parses; no code changed. Dependabot starts once this is on the default branch.
- Follow ups: none.

### 2026-12-13 · Claude (Cowork) · Agent setup

- Changed: created this `STATUS.md` from git history and `Web & Others/STATUS.md`; other agent files touched: CLAUDE.md, GEMINI.md.
- Verified: not run (documentation only, no code changed).
- Follow ups: the open items above.
- Recent commits at setup time:
  - `2026-12-13 bba9d59 docs: use raditail.arifcodes.com for Storybook links`
  - `2026-10-27 8c134a1 refactor: update project name from Raditail UI to Raditail across documentation and configuration files`
  - `2026-10-16 06ec236 ci: automate GitHub release creation on publish`
  - `2026-10-16 450114c ci: use npm trusted publishing`
  - `2026-10-16 ac2ee01 Merge branch 'main' of https://github.com/arif-js/Raditail-UI`

## Earlier history

- None yet.
