# WORKSHOP — the control room for Ragdoll Wrestler

**Repo:** `mhvnsnt/ragdoll-wrestler` (public) · **Purpose of this file:** the front door and control room. Every job in this repo starts here. · **Set up:** 2026-12-04

---

## 1. What this game is

Ragdoll Wrestler is a physics-playground variant of the wrestling work (that is the repo's own description): touch demos, practice drills, and a 3D model viewer, built as a plain web app / PWA the boss can open on his phone. It is the playful physics side of the work — the place where ragdoll feel (grab, throw, flop, pile up) gets tuned before the same moves are built into a bigger game host.

It is **not** a build-step project. There is no `package.json`, no bundler, and no compile step in the repo: `index.html` loads plain scripts in order and the folder is the app.

State of the repo at this writing (verified 2026-12-04, live inventory via the GitHub connector plus a local clone checked file by file):

- Default branch `main`, head commit `fcedb0abedf45ea6c9e8aaa31b9d097faa3059f3` (2026-11-27, merge of PR #13, the PULL-IN-FIRST LAW).
- Last code commit was 2026-10-27 (`9a30eda2`, working-method statement). Everything merged since then is rules/docs — PR #12 (HANDOFF, 2026-11-22) and PR #13 (2026-11-27). The game code itself has not changed since October.
- **0 open issues.** **3 open pull requests**, all docs/rules: #7 (ANTI-CLOBBER LAW, 2026-10-17 — HANDOFF.md notes PR #8 already merged those laws, so #7 may be a superseded duplicate), #10 (sourcing rule, 2026-11-19), #11 (pre-made parts first rule, 2026-11-20).
- **No root README.md.** Pickup starts at `HANDOFF.md`, `AGENTS.md`, and `WORKING-METHOD.md`.
- Size: 54 tracked files, about 16 MB on disk in a local clone — most of it the six Quaternius FBX models in `examples/` (about 15 MB). `HANDOFF.md` says 4.2 MB (2026-11-22); that number is stale against the current tree — reconciling it is queue item #1 in `WORK_QUEUE.md`.
- The only CI is `.github/workflows/no-deletion-guard.yml`. There are no tests, no lint, and no build workflow — because there is no build.
- A 2026-12-04 processing sweep served the app locally and it **boots and runs** (2D ragdoll physics scene live). That is a local proof, not a phone proof — see `WORK_QUEUE.md` item #2.

## 2. Where everything lives

| Thing | Place |
|---|---|
| Pickup doc (read first) | `HANDOFF.md` (last updated 2026-11-22) |
| Agent law (binding) | `AGENTS.md` — Anti-Clobber Laws, no-data-loss rules, MERGE-IT-YOURSELF LAW, PULL-IN-FIRST LAW |
| Owner rules | `docs/RULES.md` (sale-status rule), `docs/NO-DATA-LOSS-RULES.md`, `docs/RENDER-ORIENTATION.md` (locked render method) |
| Working method | `WORKING-METHOD.md` — source material is a construction kit; anything proprietary is replaced with the boss's own original material |
| App entry | `index.html`, `app.js` (567 lines: matter-js demos, Hammer touch), `styles.css` |
| 3D model viewer | `model-viewer.js` (three.js r147, FBX/GLTF loaders) |
| PWA shell | `manifest.json`, `sw.js` (service worker), `icons/` |
| Drills | `content/drills/01–07` (pose, jiggle-bone, cloth/softbody, ragdoll, binding, rigging, softbody-deformation labs) |
| Model data | `content/models.json` + generated `content/models-data.js` ("do not hand-edit" — generated from the JSON) |
| Example models | `examples/quaternius/` — 6 CC0 FBX bodies (Warrior, Ranger, Rogue, Wizard, Cleric, Monk) + `License.txt` |
| Tools | `tools/partposer/` (pose/creation suite, plain HTML), `tools/tripo-pull/` (Python model downloader, `requirements.txt`) |
| Vendored libraries | `vendor/` — three.js r147, matter-js, hammer.js, marked, fflate, each with its LICENSE; provenance in `vendor/SOURCES.md` |
| Render tools | `docs/tpose-refs/_tools/` (Blender T-pose render scripts for the locked orientation) |
| CI | `.github/workflows/no-deletion-guard.yml` — see `PIPELINES.md` |
| This workshop set | `WORKSHOP.md`, `BOARD.md`, `WORK_QUEUE.md`, `PIPELINES.md`, `TOOLCHAIN.md`, `AGENT_WORKFLOW.md`, `INDUSTRY_STANDARD.md` |

## 3. Reading order for any new job

1. `HANDOFF.md` — what is done, what is stuck, what the goal is.
2. `AGENTS.md` — the law. Anti-Clobber first, then no-data-loss, merge-it-yourself, pull-in-first.
3. `WORKING-METHOD.md` and `docs/RULES.md` — how source material may be used, and the sale-status rule.
4. This file, then `BOARD.md` (claim your work), `WORK_QUEUE.md` (what is next), `PIPELINES.md` and `TOOLCHAIN.md`.
5. For any render work: `docs/RENDER-ORIENTATION.md` — the orientation is locked, do not guess it.

## 4. The boss's rules (apply to every job here)

- **The boss is the boss.** Direct, plain words, work and results first. Report what landed, with proof.
- **Stabilization before new features.** The three stuck rule PRs and the stale state docs get settled before any new drill or demo gets built. The queue in `WORK_QUEUE.md` is ordered that way on purpose.
- **Branch → PR → merge, always.** Never push to `main` directly. Per `AGENTS.md` (MERGE-IT-YOURSELF LAW): a PR that is mergeable, CI-green, deletion-clean and verified gets merged by the agent — do not leave it for the boss. A red, conflicting, or lossy PR stays open with a comment naming the blocker.
- **Proof on screen.** A physics change is proven in the live app the boss can open and poke at on his phone — never by a commit message or a report alone (`HANDOFF.md` §4).
- **Phone-only.** The boss opens this on his phone. Touch demos must work there with no setup steps for him.
- **Big binaries are tracked by checksum manifest, not by faith.** The six FBX models are the big binaries here; today there is no committed checksum manifest for them. Closing that gap is queue item #1.
- **Credentials never get committed.** `tools/tripo-pull/` reads `TRIPO_API_KEY` from the environment only — the name may appear in docs, the value never does, in any doc or commit.
- **Originals stay pristine / pull in first.** Do not hand-build what already exists and works (PULL-IN-FIRST LAW, `AGENTS.md`). Vendored libraries stay exactly as pulled — `vendor/SOURCES.md` records why (for example, do NOT rebuild hammer.js from master; the 2.0.8 release build is the working one).
- **No deletions without the check.** Read the deletion list before every commit and merge. The no-deletion guard enforces it on PRs.

## 5. How a job starts and ends

**Start:** read in the order above → check `BOARD.md` for active claims → add your claim row → take the top unblocked item from `WORK_QUEUE.md` (or the job the boss named) → cut a feature branch.

**End:** the app still boots and the demo you touched still works in a real browser/phone check → PR opened with proof → merged only when it merges cleanly, the no-deletion guard is green, and the deletion list is empty → claim row on `BOARD.md` closed with the state you left behind → `HANDOFF.md` updated in the same PR if the state of the game changed.

If any step cannot be done, say which one, why, and what would unblock it. A named blocker with a next step is a result; silence is not.
