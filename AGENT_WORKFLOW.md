# AGENT WORKFLOW — how an agent does a job in Ragdoll Wrestler

**Repo:** `mhvnsnt/ragdoll-wrestler` (public) · **Purpose of this file:** the step-by-step for any agent picking up work here, from first read to merged PR. The binding law lives in `AGENTS.md`; this file is the plain how-to that follows from it. · **Set up:** 2026-12-04

---

## 1. Before you touch anything

1. Read `HANDOFF.md`, then `AGENTS.md`, then `WORKING-METHOD.md` and `docs/RULES.md`. There is no README; those four are the pickup.
2. Read `WORKSHOP.md` and this file. Check `BOARD.md` for active claims and `WORK_QUEUE.md` for the ordered queue.
3. Check the open PRs (today: #7, #10, #11 — all rules/docs) and the recent commits on the area you will touch. Do not start work that duplicates an open PR.
4. Verify your tree is complete before you edit: 54 tracked files at head `fcedb0ab` (2026-11-27) is the reference count from the 2026-12-04 inventory. A tree missing files you did not delete is damaged — stop and report, do not commit from it (Anti-Clobber Laws, `AGENTS.md`).

## 2. Claim and branch

5. Add your claim row to `BOARD.md`: date, agent/session name, exact files or area, one plain sentence on the job.
6. Take the top unblocked item from `WORK_QUEUE.md`, or the job the boss named. Stabilization items outrank features.
7. Cut a feature branch from current `main`. Name it for the job (`docs/…`, `fix/…`, `drill/…`). Never work on `main` directly.

## 3. Do the work

8. **Pull in first** (PULL-IN-FIRST LAW): before hand-building anything — a library, a rig, an animation, a tool — search for the existing finished thing and wire it in. Hand-building is only for the gap nothing existing covers, and your PR must say what you searched.
9. **Source material is a construction kit** (`WORKING-METHOD.md`): tools, pipelines, rigs, and conventions may be used; proprietary characters, names, logos, and branding are replaced with the boss's own original material.
10. **Work on the real files, in the repo.** Nothing in `/tmp` or any wipeable location (no-temp-storage law, `HANDOFF.md` §4). Checkpoint as you go; the repo is the save.
11. **Vendored code is read-only in practice.** Do not patch, rebuild, or upgrade anything under `vendor/` inside an unrelated job — `vendor/SOURCES.md` records version traps (hammer.js master build, three.js r147) that a casual upgrade will hit. A vendor change is its own claimed job with its own proof.
12. **Generated files:** edit `content/models.json`, never `content/models-data.js` by hand; regenerate and commit both together.
13. **Credentials never enter the repo.** `TRIPO_API_KEY` and anything like it stay in the environment. Names of keys may be written; values never.

## 4. Prove it

14. Serve the folder and open the app. The thing you changed must work in the browser; for anything the boss will use, the standard is the live app on a phone (proof-on-screen rule). Physics that was never felt is not proven.
15. For renders, follow `docs/RENDER-ORIENTATION.md` exactly and look at the render with your own eyes — front to camera, full colour, nothing flat.
16. Read the deletion list before every commit: `git status` + diff stat. Every deleted file must be one your task meant to delete, and the commit message names it. An unexplained deletion is a hard stop.

## 5. Land it

17. Open the PR from your branch. The `no-deletion-guard` workflow must be green; an empty deletion list is the expected state.
18. **Merge it yourself when it is clean** (MERGE-IT-YOURSELF LAW): mergeable + guard green + proof attached = merge, with a merge commit — never rebase, squash, or force-push. Do not leave a clean PR open for the boss.
19. A red, conflicting, or lossy PR stays **open**, with a comment on the PR naming the exact blocker and the unblock step. The boss decides merge/close on the standing rule PRs (#7, #10, #11) — those are his calls per `HANDOFF.md` §6, not yours.
20. Update `HANDOFF.md` in the same PR if the state of the game changed. Close your claim row on `BOARD.md` with the state you left behind.

## 6. Report to the boss

Plain, simple words. Work and results first: what landed (PR link), what was verified and how, what is still open, and the one next step. Never claim "done" for anything you did not check. A named blocker with an unblock step is a good report; silence and guesses are not.
