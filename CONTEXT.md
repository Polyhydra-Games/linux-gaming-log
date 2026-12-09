# linux-gaming-log: durable context

Last updated: 2026-12-08. Keep this file current so the discussion does not
restart from zero. Each session appends to "Decisions" and "Open" rather than
rewriting history.

## What this covers

The `Polyhydra-Games/linux-gaming-log` repo (public). Eleventy 3 static site on
Node 22 with data under `data/` (machines, log, tips, games), JSON Schemas in
`schemas/` and a loader and validator in `scripts/`. It is related to
`lancer1977/mindblank` (a field-notes digital garden) and reuses its look; this
repo is the structured log. Build: `npm ci`, `npm run validate`, `npm run build`.

## Repos

| Repo | Where | Role |
| --- | --- | --- |
| linux-gaming-log | `~/code/linux-gaming-log` | The log and tips site (this repo). No `~/projects` hub names it. |
| mindblank | https://github.com/lancer1977/mindblank | Related digital garden; not part of this repo. |

## Decisions

- 2026-11-23: initial public site committed, then CI set to run on GitHub-hosted `ubuntu-latest` (commit history).
- Standing content rules (`CONTRIBUTING.md`): do not invent facts, no secrets, no private or LAN IPs, machines are named by role id only.

## Open

- Branch mismatch: `CONTRIBUTING.md` and `AGENTS.md` say to branch from and open PRs to `main`, and the GitHub default branch is `main`; the GOAL.md rollout targets `dev`. `pages.yml` deploys on push to `main`. Not changed here.
- A branch `rescue/2026-11-25/ci-1-pool-ci` exists on the remote; its purpose is not documented.
