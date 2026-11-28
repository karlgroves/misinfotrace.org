# misinfotrace.org — Backlog plan

As of 2026-11-28. Tier 6. Tracker: GitHub karlgroves/misinfotrace.org
(local checkout `AFixt/misinfo-trace-landing`).
Sources read: 1 open issue, 1 open PR, memory `backlog/github/karlgroves__misinfotrace.org.md`,
no Jira, local `origin/develop`@9195b7d (2026-10-31), `package-lock.json` on the checked-out
branch, `gh pr view 5` (read-only).
Not checked: npm audit / osv on `develop`, the live Netlify site, the Playwright suite.
Local refs are stale: memory says PR #13 merged 2026-11-14 (867f2d2c), which is not in the
local `origin/develop`.

## Goal

`develop` has no high-severity advisory (#14 closed). The Support page (PR #5) is either
merged or closed, by Karl's decision.

## Definition of Done

- [ ] #14 closed by a merged PR that says "Closes #14".
- [ ] `osv-scanner scan --lockfile=package-lock.json` on `develop` does not report
      GHSA-fc5q-39xc-vjpf.
- [ ] `npm run check` passes on the PR branch (lint:md, contrast, e2e, site checks).
- [ ] PR #5 is merged after a `/pr-review` verdict, or closed, per Decision 1.
- [ ] Every merged PR has a `/pr-review` verdict recorded at its head SHA.
- [ ] Karl merges `develop` into `main` when he wants it live (Netlify production).

Nothing outside this list is required for Done.

## Current state

- measured: the repo has no GitHub workflows, so no check ever reports (memory, 2026-11-14).
  Local `npm run check` is the gate.
- measured: picomatch 2.3.2 sits in the lockfile three times, under `anymatch`, `micromatch`
  and `readdirp`. The top-level copy is 4.0.7.
- hypothesis: those three are dev/build-only copies (chokidar 3 via Eleventy). Not checked
  with `npm ls picomatch`.
- measured: PR #5 is a draft since 2026-09-11. Head 0c700e4. It is 8 commits behind local
  `origin/develop` and has 0 reviews.
- measured: the main checkout is on `feature/support-page` with untracked `.claude/` and
  `.npmrc`. Those are pre-existing. Do not touch them.
- measured: memory notes a follow-up: dev-only `markdownlint-cli2` keeps markdown-it
  advisories until a semver-major bump. No issue tracks it.

## Finish first: existing work

1. PR #5 (Support page, draft). Wait for Decision 1. If yes: rebase onto `develop`,
   run `npm run check`, mark ready, `/pr-review`, fix, merge. If no: Karl closes it.
WIP rule: no more than 2 PRs open at once.

## Work items (in order)

### Milestone 1 — clear the advisory

| Ref | Done when | Verify | Size | Depends on |
|---|---|---|---|---|
| #14 picomatch 2.3.2 GHSA-fc5q-39xc-vjpf | no picomatch below the fixed version in the lockfile | `npm ls picomatch`; `osv-scanner scan --lockfile=package-lock.json`; `npm run check` | S | none |

Method: first confirm the fixed 2.x version on osv.dev. Prefer a parent bump. Use a
scoped override only when no parent release fixes it.

### Milestone 2 — Support page

| Ref | Done when | Verify | Size | Depends on |
|---|---|---|---|---|
| PR #5 Support page | merged or closed per Decision 1 | `gh pr view 5 --json state` | M | Decision 1 |

## Close or defer (not in this plan)

- Defer: the markdownlint-cli2 major bump (markdown-it 15.x advisories, memory 2026-11-14).
  It has no issue. It comes back if a fleet-security issue is filed for it.

## Decisions needed from Karl

1. Ship the Support page (PR #5)? Recommended: yes, if the cost table and the
   non-501(c)(3) wording are still accurate; otherwise close it. It has waited since
   2026-09-11. Blocks: Milestone 2.

## Guardrails against drift

- New issues filed after 2026-11-28 do not enter this plan unless they block a Done line.
  They go to the tracker, not here.
- No refactors, upgrades or "while I'm here" changes beyond the listed items.
- Each PR maps to one listed item and says "Closes #N" or "Part of #N".
- Change this plan only by editing it with a dated Change log line stating why.
- Stop condition: when every Done line is checked, stop and report. Do not keep polishing.
- Site claims must match what the `misinfo-trace` research has produced (README).
- PR #5 takes no payments. Do not add payment fields or amounts.
- Never merge to `main`. That is a production deploy and is Karl's.

## Risks

1. measured: local refs are stale. Mitigation: read `origin/develop` after a fetch in a
   worktree before branching.
2. hypothesis: an override for picomatch 2.x breaks Eleventy's watcher. Mitigation: run
   `npm run build` and `npm run check` after the change.
3. hypothesis: PR #5 money figures are out of date after 2.5 months. Mitigation: Karl
   confirms them in Decision 1.
4. measured: the e2e tests need private `@afixt` packages (`npm login`). Mitigation: if
   npm returns E401, ask Karl to log in.

## Change log

- 2026-11-28: Created from the backlog (1 issue, 1 PR, no Jira).
