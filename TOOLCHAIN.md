# TOOLCHAIN — the exact tools Ragdoll Wrestler runs on

**Repo:** `mhvnsnt/ragdoll-wrestler` (public) · **Purpose of this file:** every tool, library, and version this repo actually uses, where it came from, and the traps already learned. If a tool is not listed here, the repo does not use it. · **Set up:** 2026-12-04

---

## 1. Runtime stack (all vendored, all plain scripts)

There is no package manager, no lockfile, and no install step. Every library is a dist file committed under `vendor/`, with its LICENSE beside it and its provenance written in `vendor/SOURCES.md`. Versions below are exactly what that file records (verified 2026-12-04).

| Library | Version | Used for | Source |
|---|---|---|---|
| three.js | r147 (UMD build) + `FBXLoader.js`, `GLTFLoader.js`, `OrbitControls.js` from the same era | 3D model viewer (`model-viewer.js`), PartPoser tools | github.com/mrdoob/three.js, MIT |
| fflate | 0.8.2 (UMD) | Required by FBXLoader for compressed binary FBX | github.com/101arrowz/fflate, MIT |
| matter-js | 0.20.x line (official built dist, `matter.min.js`) | All DEMOS tab 2D physics: ragdoll, jiggle tower, zero-g orbit | github.com/liabru/matter-js, MIT |
| hammer.js | **2.0.8 release build** (banner reads v2.0.7 — known quirk) | Touch gestures: tap / press / pan / pinch / swipe in `app.js` | github.com/hammerjs/hammer.js, MIT |
| marked | v18.1.1, UMD/IIFE build bundled locally with esbuild from the verified source | Rendering DRILLS tab Markdown | github.com/markedjs/marked, MIT |

**Traps already learned — do not relearn them:**

- **Do NOT rebuild hammer.js from its master branch.** The master ES6-class rewrite has an input-init regression (the `Input` constructor calls `init()` before subclasses set `evEl`/`evWin`, so no gesture ever fires — verified empirically, recorded in `vendor/SOURCES.md`). The 2.0.8 release build is the working one.
- **Do NOT "upgrade" three.js casually.** r147 is deliberate: the last era with global-`THREE` UMD scripts and UMD loaders. A newer three.js means ES modules and a build step — a design change for the boss, not a cleanup.
- **marked v18 ships ESM-only upstream.** The vendored file is a local esbuild bundle (`src/marked.ts --format=iife --global-name=marked --minify`), verified at pull time: `marked.parse("# hi")` → `<h1>hi</h1>`. Rebuilding it means repeating that step and that check.
- Double-tap is disambiguated manually in `app.js` (320 ms window), not via Hammer's multi-tap recognizer.

## 2. App files

| File | Lines (2026-12-04) | Job |
|---|---|---|
| `index.html` | 178 | Page shell, tab panels (DEMOS / DRILLS / VIEWER / ABOUT), script load order |
| `app.js` | 567 | matter-js demo scenes, Hammer touch wiring, drill loading |
| `model-viewer.js` | 250 | three.js viewer: FBX/GLTF load, orbit controls |
| `styles.css` | 446 | All styling, phone-first |
| `sw.js` | 49 | Service worker (PWA offline cache) |
| `manifest.json` | — | PWA manifest: "Ragdoll Wrestler", standalone, any orientation |

## 3. Content and assets

- **Models:** Quaternius FBX bodies in `examples/quaternius/` — Warrior, Ranger, Rogue, Wizard, Cleric, Monk (2.1–2.8 MB each, ~15 MB total), CC0-1.0 (`License.txt` in the folder; license also recorded per model in `content/models.json`). Rigged and animated (Warrior: 14 clips — Idle, Walk, Run, attacks, Death).
- **External model entries:** `content/models.json` also lists wrestling-move FBX references (e.g. AssistedCutter, BrainBuster) with source "terabox" — they live outside the repo, too big to bundle. They are references, not shipped assets; do not count them as in the game.
- **Icons:** SVG only, in `icons/` (192 / 512 / apple-touch).
- **No checksum manifest exists yet** for the FBX files — `WORK_QUEUE.md` item #1, with the hashes measured 2026-12-04 recorded there.

## 4. Tools

| Tool | Where | Needs | Notes |
|---|---|---|---|
| PartPoser + creation suite | `tools/partposer/*.html` | A browser; models served from the repo via `raw.githubusercontent.com` | Three.js TransformControls gizmo + 10 precision sliders; see its `README.md` |
| tripo-pull | `tools/tripo-pull/tripo-pull.py` | Python + `requirements.txt`; Blender only for `--to fbx/obj/usdz` conversion; `TRIPO_API_KEY` env var for private models only | Verifies downloads (magic bytes, mesh/texture counts); exit 1 on any failure; never leaves partial files |
| T-pose render scripts | `docs/tpose-refs/_tools/tpose_render_cycles.py` (+ `…_faceY.py` variant) | Blender 4.0.2, run under `xvfb-run -a` with `env -u PYTHONPATH` (bare `blender -b` segfaults on this VM — per `docs/RENDER-ORIENTATION.md`) | Implements the locked render orientation; front camera on −X, ortho, 2048×2048 |

## 5. What is deliberately NOT in the toolchain

- No Node, npm, bundler, or transpile step for the app.
- No test runner, linter, or formatter config anywhere in the repo (verified in the 2026-12-04 tree listing).
- No database, backend, or accounts — the app is fully static.
- No secrets in the repo. The only credential-shaped thing in the project is `TRIPO_API_KEY`, environment-only.

If a job needs one of these, that is a proposal for the boss (via `WORK_QUEUE.md`), not a silent addition.
