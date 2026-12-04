# INDUSTRY STANDARD — Ragdoll Wrestler against 2026 studio practice

**Repo:** `mhvnsnt/ragdoll-wrestler` (public) · **Purpose of this file:** an honest scorecard. Each common 2026 studio practice is labelled **Verified / Partial / Missing / Unknown** from what the 2026-12-04 live inventory actually read in this repo — files, workflows, and listings, not promises. Where a practice does not fit a no-build static web app, the row says so instead of inventing a gap. · **Set up:** 2026-12-04

---

| # | Practice (2026 studio standard) | Verdict | Evidence from the 2026-12-04 inventory |
|---|---|---|---|
| 1 | Trunk-based git: short-lived branches → PR → `main` | **Verified present** | Repo law in `AGENTS.md` + `HANDOFF.md` §4 ("Branch → PR → merge, always. Never push to main directly"); recent history matches it — PRs #12 and #13 landed as merge commits on `main` (head `fcedb0ab`, 2026-11-27) |
| 2 | CI on every PR | **Partial** | Exactly one workflow exists: `no-deletion-guard.yml`, and it does run on PR open/sync/reopen/label events. But it checks only deletions — nothing verifies the app still works (see row 4) |
| 3 | No-deletion / anti-clobber guard | **Verified present** | `no-deletion-guard.yml` fails any PR whose diff deletes files unless the boss adds the `approved-deletion` label; the full Anti-Clobber Laws are at the top of `AGENTS.md`, with `docs/NO-DATA-LOSS-RULES.md` behind them |
| 4 | Automated verification (tests / smoke checks) | **Missing** | No test files, test runner, lint, or boot check anywhere in the 54-file tree. For this app the fitting minimum is a reference/smoke check (files `index.html` loads exist; `models-data.js` matches `models.json`; `sw.js` cache list matches disk) — `WORK_QUEUE.md` item #6 |
| 5 | Build pipeline | **Not applicable — by design** | No build step exists and none is needed: plain scripts, vendored UMD libraries, static hosting (`vendor/SOURCES.md` records the r147 choice made for exactly this). A "missing build" label here would be inventing a gap |
| 6 | Release pipeline / versioning | **Missing** | No tags, no releases, and no version number recorded in the repo. `main` is the de facto release; the service worker (`sw.js`) is the real update risk and has no recorded cache-version discipline — `PIPELINES.md` §6 |
| 7 | Architecture / design decision records (ADRs) | **Partial** | No ADR folder, but two real decisions are written down with their reasons where they belong: the three.js r147 / no-build choice and the hammer.js 2.0.8 trap in `vendor/SOURCES.md`, and the locked render orientation with its history in `docs/RENDER-ORIENTATION.md`. Decisions exist; a single ADR home does not |
| 8 | Asset provenance (source + license per asset) | **Verified present** | Strong for a repo this size: `vendor/SOURCES.md` gives source, version, and license for every vendored library with LICENSE files beside the code; Quaternius models are CC0 with `examples/quaternius/License.txt` and per-model license fields in `content/models.json`; external (terabox) references are marked as external, not shipped |
| 9 | Asset provenance by checksum manifest | **Missing** | No checksum/manifest file exists in the tree. The six FBX models (~15 MB) are the big binaries; their SHA-256 hashes were measured during this inventory and are queued for a committed manifest — `WORK_QUEUE.md` item #1 |
| 10 | Performance budgets (load size, frame time, asset caps, enforced) | **Missing** | No budget numbers or checks anywhere in the repo. The honest budget for this app is page weight and phone frame rate: the vendored scripts alone are ~1 MB and the FBX models 2.1–2.8 MB each, with nothing measuring or capping either |
| 11 | Secret scanning | **Partial** (as a rule) / **Missing** (in CI) | The rule is clear and followed in the tree: no credentials in the repo; `TRIPO_API_KEY` is environment-only in `tools/tripo-pull/`. But there is no gitleaks config or scanning workflow — the scan is an agent habit, not a machine gate |
| 12 | Branch protection on `main` | **Unknown** | Nothing inside the repo states whether GitHub enforces PR-only merges or required checks on this public repo. The rules say PR-only; whether the settings enforce it cannot be read from the files. Verify in GitHub Settings → Branches and record the answer here |
| 13 | Hosting / deploy record | **Unknown** | The app is plainly built to be served statically and installed as a PWA, but no file in the repo records where the public phone link is hosted or how a merge reaches it. Write it down in `PIPELINES.md` when verified |
| 14 | Handoff / pickup documentation | **Verified present** | `HANDOFF.md` (2026-11-22) plus `AGENTS.md`, `WORKING-METHOD.md`, and `docs/` rules — a new agent can pick the repo up cold. Its gaps are named, not hidden: stale size/date lines (queue item #4) and no root README (queue item #5) |
| 15 | Issue tracking with acceptance terms | **Missing** (nothing to track against) | **0 open issues** (verified 2026-12-04) and no issue templates. Work is tracked in `HANDOFF.md` §6 as owner decisions instead. That works at this size, but the three stuck rule PRs show its limit: decisions with no owner and no deadline sit for weeks |

## How to read this table

- **Verified present** means the thing was read in the repo during the 2026-12-04 inventory — a file, a workflow, a listing. Not a promise, not a plan.
- **Partial** means the pieces exist but a link in the chain is missing (usually: the rule is written, the machine gate is not; or the backlog says otherwise).
- **Missing** means the inventory looked in the places it would live — the full 54-file tree listing, `.github/workflows/`, and the root docs — and did not find it. If a file exists somewhere unusual, correct this table in the PR that points at it.
- **Unknown** means the fact lives outside the repo's files (GitHub settings, hosting). Unknowns are queue items, not embarrassments.

## The short version for the boss

What is genuinely strong here: the anti-clobber guard, the vendored-library provenance (`vendor/SOURCES.md` is better than most commercial repos manage), the handoff doc, and the add-only merge discipline. What a studio would fix first, in this order: commit the checksum manifest, prove the app on a phone and write it down, settle the three stuck rule PRs, and add one small smoke check so a broken page cannot merge green. That is exactly the order `WORK_QUEUE.md` is written in.
