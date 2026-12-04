# BOARD — who is working on what in Ragdoll Wrestler right now

**Repo:** `mhvnsnt/ragdoll-wrestler` (public) · **Purpose of this file:** the claim board. It stops two agents from working the same files at the same time without knowing it. · **Set up:** 2026-12-04

---

**Read this file before you touch app code, drills, or the model data.** This repo is small — 54 tracked files — which makes collisions *more* likely, not less: almost every real job touches `app.js`, `index.html`, or `content/`. The repo's own history also shows the failure this board prevents: three rule PRs (#7, #10, #11) have sat open since October/November 2026 because nobody owned the merge/close call, and one of them (#7) may already be merged in substance via PR #8.

## The rules

1. **Look before you start.** Read the Active Claims table below, then check the open PR list and the recent commits on the area you are about to touch. If someone is mid-work in your area, do not start a second, conflicting edit — coordinate in your claim line or pick a different area.
2. **Claim before you edit.** Add one row to Active Claims: today's date, your agent/session name, the exact files or area, and one plain sentence on what you are doing. One claim per work item.
3. **Branch → PR → merge.** All work lands through a feature branch and a PR (see `AGENT_WORKFLOW.md`). Never push work-in-progress to `main`.
4. **Close your claim when you stop**, finished or not, and say the state you left behind (app boots or not, PR number, what is still open). A stale claim older than a day with no commits is free for the next agent to take over — note the takeover in the row.
5. **Deletions are named, never silent.** Before every commit and every merge, read the deletion list. Every deleted file must be one your task meant to delete. The `no-deletion-guard` CI workflow fails any PR that deletes files unless the boss adds the `approved-deletion` label. Full text: Anti-Clobber Laws at the top of `AGENTS.md`, and `docs/NO-DATA-LOSS-RULES.md`.
6. **No sparse or partial checkouts for commits.** A commit made from a tree that cannot see the whole repo silently deletes what it cannot see. Verify your tree matches the branch (54 tracked files at head `fcedb0ab`, 2026-11-27) before you commit. If the trees do not match, stop.
7. **Do not touch another lane's work.** Never delete or overwrite work another agent left in progress. If it blocks you, say so on this board and in your report to the boss.
8. **Generated files are not claimed by hand.** `content/models-data.js` says "generated from `content/models.json` — do not hand-edit." Claim the JSON and the generator step, not the generated file.

## Active claims

| Date | Agent / session | Files / area | What they are doing | State left behind |
|---|---|---|---|---|
| 2026-12-04 | Muse (workshop setup, side chat "ragdoll-wrestler — studio workflow") | Root docs only: `WORKSHOP.md`, `BOARD.md`, `WORK_QUEUE.md`, `PIPELINES.md`, `TOOLCHAIN.md`, `AGENT_WORKFLOW.md`, `INDUSTRY_STANDARD.md` | Building the workshop/studio workflow system from a live inventory of this repo, same set as Brutal-Fist / font-wizard / Infinity-Fighter | Closed on landing — see the PR for this set; no game code, drills, models, or vendor files touched |

## Recently closed

| Date closed | Agent / session | Area | Result |
|---|---|---|---|
| — | — | — | Nothing closed yet. This board starts 2026-12-04. |

## Standing notes

- **The three open rule PRs are unclaimed work, not active claims:** #7 (anti-clobber, possibly superseded by merged #8), #10 (sourcing rule), #11 (pre-made parts first). Whoever takes queue item #3 in `WORK_QUEUE.md` claims them here first. The merge/close decision itself is the boss's, per `HANDOFF.md` §6.
- **No open issues exist** (verified 2026-12-04). Anything new goes through `WORK_QUEUE.md` first, not straight to code.
