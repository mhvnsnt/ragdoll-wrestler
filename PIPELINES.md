# PIPELINES — how work flows through Ragdoll Wrestler

**Repo:** `mhvnsnt/ragdoll-wrestler` (public) · **Purpose of this file:** every route work can take — code, content, models, and docs — from a local folder to the boss's phone, with the check that guards each step. · **Set up:** 2026-12-04

---

## 1. The shape of the app (why the pipelines look like this)

There is **no build pipeline** in this repo, and that is by design, not by accident: `vendor/SOURCES.md` records that three.js r147 was chosen because it is the last era shipping global-`THREE` UMD scripts — "no ES-module build step, works from file:// and plain static hosting." So:

- `index.html` loads vendored scripts in a fixed order (matter-js → hammer.js → marked → three + fflate + FBXLoader + OrbitControls + GLTFLoader), then `content/models-data.js`, `app.js`, and `model-viewer.js`.
- Serving the folder statically (or opening `index.html`) **is** the run. There is nothing to compile.
- The PWA shell (`manifest.json` + `sw.js`) makes it installable and offline-capable on the boss's phone.

Any proposal that adds a bundler, a transpile step, or a package manager is a design change, not a cleanup — it goes to the boss first (see `WORK_QUEUE.md` item #6 for the one small exception: a plain check script, no build).

## 2. Code pipeline (app.js / model-viewer.js / styles.css)

1. Claim the work on `BOARD.md`. Cut a feature branch from current `main`.
2. Edit plain files. No generated code in the app itself — the one generated file is `content/models-data.js` (see §3).
3. **Local check (mandatory):** serve the folder (`python3 -m http.server` or any static server) and open it. The demo you touched must run; the other tabs must still load. A change that was never opened is not done.
4. Read the deletion list (`git status`, diff stat). Empty, or every deletion named and intended (Anti-Clobber Laws, `AGENTS.md`).
5. PR → no-deletion guard runs → merge per the MERGE-IT-YOURSELF LAW when clean and green → update `HANDOFF.md` in the same PR if game state changed.

## 3. Content pipeline (drills and model data)

- **Drills:** Markdown in `content/drills/01–07`, rendered in the DRILLS tab by the vendored `marked` parser. Adding a drill = add the Markdown file and wire it into the app's drill list in the same PR; proof is the drill rendering in the app, not the file existing.
- **Model data:** `content/models.json` is the source. `content/models-data.js` is **generated from it** (its header says so) and must never be hand-edited. Change the JSON, regenerate the JS, commit both together. A PR that changes one without the other is out of sync — queue item #6 in `WORK_QUEUE.md` adds a machine check for exactly this.
- **Example models:** FBX files live in `examples/quaternius/` with `License.txt` (CC0). A new model enters only with its source and license named in `content/models.json`, and — once queue item #1 lands — its SHA-256 in the checksum manifest.

## 4. Model / tool pipelines

- **PartPoser** (`tools/partposer/`): plain HTML tools (`partposer.html`, `creation-suite.html`) built on three.js TransformControls/OrbitControls. They load GLB models hosted on the repo via `raw.githubusercontent.com`. No build; open the HTML to run.
- **tripo-pull** (`tools/tripo-pull/tripo-pull.py`): the one Python tool. `requirements.txt` is its dependency list; `TRIPO_API_KEY` comes from the environment only, and only for private models — public share links need no key. It verifies every download (GLB magic bytes + mesh/texture counts) and never leaves partial files. Models it pulls land outside this repo unless a job says otherwise; a model being pulled is not a model in the game until it is wired into `content/` and proven in the viewer.
- **T-pose renders** (`docs/tpose-refs/_tools/`): Blender scripts implementing the locked render orientation in `docs/RENDER-ORIENTATION.md`. Renders are proven by looking at them (face/front to camera, full colour) — the doc's own-eyes rule, not by the script exiting clean.

## 5. CI pipeline (what GitHub actually runs)

| Workflow | Trigger | What it does | State |
|---|---|---|---|
| `no-deletion-guard.yml` | PR opened / synchronize / reopened / labeled / unlabeled | Fails the PR if the diff deletes any file, unless the PR carries the `approved-deletion` label | **Verified present** — the only workflow in `.github/workflows/` |

That is the whole CI. There is no build job (nothing to build), no test job, no lint, and no deploy workflow in the repo. How the app reaches its public phone link is **not recorded in the repo** — treat the hosting route as Unknown until someone writes it down (see `INDUSTRY_STANDARD.md`).

## 6. Release pipeline

There is none, and for a static PWA that is mostly fine: `main` is effectively the release. There are no tags or releases recorded in the repo, and `sw.js` is the versioning risk that matters — a stale service-worker cache can serve the boss an old app after a merge. Any PR touching `sw.js` or the file list it caches must say how the cache updates, and the phone proof in `WORK_QUEUE.md` item #2 is the check that catches it.

## 7. Docs pipeline

Docs land the same way code does: branch → PR → merge, add-only. `HANDOFF.md` is updated in the same PR as any change that alters the state of the game. This workshop set is itself an example: seven new root files, zero deletions, zero changes to existing files.
