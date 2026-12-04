# WORK QUEUE — what gets done next in Ragdoll Wrestler, in order

**Repo:** `mhvnsnt/ragdoll-wrestler` (public) · **Purpose of this file:** the ordered queue. Stabilization first, new features after. Take the top unblocked item; do not skip down the list because a lower item looks more fun. · **Set up:** 2026-12-04

Every item says **why**, the **proof** that counts as done, and its **status**. An item is only done when its proof exists and was checked — not when the work was started.

---

## 1. Full-tree inventory + committed checksum manifest for the big binaries

- **Why:** The boss's rule is that big binaries are tracked by checksum manifest. Today there is none: the six Quaternius FBX models in `examples/quaternius/` are about 15 MB of the repo's ~16 MB, and no file in the repo records their hashes. The size record also disagrees with itself: `HANDOFF.md` says 4.2 MB (2026-11-22); a 2026-12-04 local clone counts 54 tracked files / ~16 MB on disk. Their SHA-256 hashes, measured 2026-12-04 from that clone: Cleric `ddbd7082…`, Monk `f22863a8…`, Ranger `f1547ebf…`, Rogue `5b9bc7a1…`, Warrior `5840e821…`, Wizard `ddd72512…` (full hashes go in the manifest itself, not here).
- **Proof:** A manifest file committed at repo root or in `examples/` listing every FBX (and any other file over 1 MB) with full SHA-256, byte size, source, and license (Quaternius = CC0, per `examples/quaternius/License.txt` and `content/models.json`), verified by re-hashing a fresh clone; the size line in `WORKSHOP.md` and `HANDOFF.md` reconciled to the counted number.
- **Status:** Not started. First because every other verification job depends on knowing what is actually here.

## 2. Prove the current app on a phone, and record the proof

- **Why:** The repo's own bar is "physics must be felt in the build, not described in a doc" and "phone-only — no setup steps for him" (`HANDOFF.md` §3–§4). The only boot proof on record is a 2026-12-04 local sweep: served locally, the app runs and the 2D ragdoll scene simulates. Nobody has recorded the current `main` (head `fcedb0ab`) working from its public phone link — demos, drills tab, and model viewer — since the October code landed.
- **Proof:** The live app opened on a phone (or a phone-sized browser check recorded honestly as such): DEMOS tab physics runs and responds to touch, DRILLS tab renders the markdown drills, VIEWER tab loads a Quaternius FBX. Result and date written here and into `HANDOFF.md`. Any failure named exactly (which tab, which file, what error).
- **Status:** Not started.

## 3. Decide the three open rule PRs: #7, #10, #11

- **Why:** PR #7 (ANTI-CLOBBER LAW, 2026-10-17, base is an old `main`), #10 (sourcing rule, 2026-11-19), and #11 (pre-made parts first rule, 2026-11-20) have sat open for weeks. `HANDOFF.md` §6 already flags them as the boss's call, and notes #7 may duplicate PR #8, which already merged the anti-clobber laws into `AGENTS.md`. Rules sitting in open PRs are not rules — agents on `main` cannot see #10 or #11 at all. Note the overlap the boss should see: #11's pre-made-parts rule and the PULL-IN-FIRST LAW merged in PR #13 (2026-11-27) cover much of the same ground.
- **Proof:** Each PR merged, refreshed-then-merged, or closed with a reason recorded on the PR — with the deletion check clean and, for #7, a written verdict on whether it duplicates #8. The triage itself (freshness, conflicts, what each PR actually changes) is agent work and comes first; the merge/close call is the boss's.
- **Status:** Not started. Blocked on nothing except an owner for the triage (see `BOARD.md`).

## 4. Refresh HANDOFF.md to the real current state

- **Why:** `HANDOFF.md` is dated 2026-11-22 and says "last push 2026-11-20" and "three open PRs" as the in-progress state — but `main` has since merged PR #13 (2026-11-27, head `fcedb0ab`), and its 4.2 MB size line no longer matches the tree (item #1). The pickup doc is the first thing every agent reads; a stale one sends every new job wrong.
- **Proof:** `HANDOFF.md` updated in a normal add-mostly PR: correct head/date, correct size, the workshop set listed in §5, and §6 trimmed to the decisions still actually open after item #3.
- **Status:** Not started. Naturally rides with items #1–#3.

## 5. Root README.md that points to the workshop

- **Why:** There is no root `README.md`. On a public repo, the README is the front door for everyone who is not an agent — and right now a visitor lands on a file list with no explanation of what the app is, how to open it, or that it is a phone-first PWA.
- **Proof:** `README.md` on `main`: what the game is, how to run it (open `index.html` / serve the folder statically — no build step), what the tabs do, the vendored-library credits from `vendor/SOURCES.md`, and links to `HANDOFF.md`, `WORKSHOP.md`, and `AGENTS.md`. Nothing in it that the linked files contradict.
- **Status:** Not started.

## 6. Add a smoke check that can actually run in CI

- **Why:** The only workflow is the no-deletion guard. There is no test, lint, or boot check of any kind, so a broken `app.js` or a bad `sw.js` cache list would merge green as long as it deletes nothing. For a no-build static app the honest minimum is small: check that every file `index.html` references exists, that `content/models-data.js` matches `content/models.json`, and that the service worker's cached file list matches files on disk.
- **Proof:** A workflow (or a script the guard workflow also runs) that fails on a deliberately broken reference in a test PR and passes on `main`, recorded here. No new build system, no bundler — a plain script only.
- **Status:** Not started. Design is agent work; adding a workflow file is a normal PR.

## 7. Pick the next drill / demo (feature — only after 1–6 are moving)

- **Why:** The drills cover pose, jiggle bones, cloth/softbody, ragdoll, binding, rigging, and softbody deformation (labs 01–07). What comes next is **not recorded in the repo** — `HANDOFF.md` §6 names it as the boss's call, not a lane's guess. Features built before the stabilization items above would land on an unproven base.
- **Proof:** Per the boss's pick: the new drill/demo live in the app, proven on screen on a phone per item #2's standard, with `content/` and `HANDOFF.md` updated in the same PR.
- **Status:** Waiting on the boss's pick.

## 8. Land this workshop set

- **Why:** This document and its six companions only help if they are in the repo, on `main`, where agents actually read.
- **Proof:** `WORKSHOP.md`, `BOARD.md`, `WORK_QUEUE.md`, `PIPELINES.md`, `TOOLCHAIN.md`, `AGENT_WORKFLOW.md`, `INDUSTRY_STANDARD.md` present at repo root on `main`, via branch → PR → merge, no deletions.
- **Status:** In progress (drafted 2026-12-04; the `BOARD.md` claim row is already written).
