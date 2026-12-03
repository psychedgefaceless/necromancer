# Specification: Legacy Project Revival Workflow — Tasks

## Corrective Sprint Tasks

- [x] **Task 1: Patch Integrity Engine**
  - Replace hardcoded diffs with `difflib.unified_diff` from workspace files.
  - Enforce `git apply --check` before applying.
  - Remove direct file-overwrite fallback.
  - Add `core.autocrlf false` and newline normalization.
  - Implement atomic commit on patch success.

- [x] **Task 2: Guardian & Sandbox Isolation**
  - Create `SandboxRunner` with strict Docker isolation flags (`--network none`, `--read-only`, `--memory 512m`).
  - Disable dynamic execution when container runtime unavailable.
  - Add `git clean -fd` to rollback to remove untracked artifacts.
  - Verify Guardian regression blocking and rollback restoration.

- [x] **Task 3: Upload Security Hardening**
  - Implement streaming upload size enforcement.
  - Detect and reject ZIP symlinks.
  - Enforce path traversal protections.
  - Restrict CORS origins to trusted hosts.

- [x] **Task 4: Deterministic Dossier Generation**
  - Exclude volatile runtime files from source hashing.
  - Strip volatile timestamps from root dossier hash.
  - Persist dossiers to database.
  - Implement downloadable JSON and Markdown endpoints.

- [x] **Task 5: Frontend Modernization & Real Data Integration**
  - Connect Anatomy, Intent, Diagnosis, Plan, Guardian, and Dossier tabs to live backend APIs.
  - Remove simulated terminal outputs and hardcoded fallback hashes.
  - Apply Necromancer brand design kit (Obsidian `#101113`, Bone White `#E8E6DF`, Rebirth Green `#B5FF5B`).
  - Achieve clean production build and 0-warning lint check.

- [x] **Task 6: Regression Verification & Documentation**
  - Validate 15/15 automated tests covering all security and regression pathways.
  - Document complete deliverables inventory.

## Day 5 — Verification (2026-12-03, local only — verified this session)

Evidence: see `DEMO_READINESS.md`. Only the items below were verified;
nothing below ticks deploy, demo video, or a full Guardian PASS.

- [x] **Day 5a: End-to-end integration (local)**
  - Backend + frontend served locally; real E2E run on `sample_legacy_app.zip` only.
  - Project `1af30683-619a-473d-bf5b-ebe5e76fa212`, workflow `33c6d44a-4cfe-49a3-ad3c-d1bdf55c0aea`,
    patch `11f30609-4d10-412c-844e-618189baeecf` applied (`db.php`, `login.php`).
  - Anatomy / Intent / Diagnosis / Plan all returned real data (see DEMO_READINESS.md §3).
- [x] **Day 5b: Security acceptance tests**
  - `pytest -v`: 15 passed, 2 warnings (deprecations only), re-run after edits: 15 passed.
- [x] **Day 5c: Frontend build & lint**
  - `npm run lint`: 0 warnings, 0 errors. `npm run build`: exit 0.
  - Removed the hard-coded Guardian `[PASS]…` fallback in `App.tsx`; `needs_review`
    is now shown honestly, and the dossier is fetchable in that state.
- [x] **Day 5d: Deployment config (files only — NOT deployed)**
  - Added `backend/Dockerfile`, `render.yaml`, `.dockerignore`,
    `frontend/.env.example`, updated `backend/.env.example`, README Deployment section.
  - `VITE_API_BASE_URL` now configurable; CORS remains env-driven.
- [x] **Day 5e: Demo readiness documentation**
  - Added `DEMO_READINESS.md` with verified results, exact commands, 2:30 demo
    steps, fallback, and the list of what still needs a human.
- [ ] **Day 5f: Deploy and smoke-test (NOT DONE)**
  - No live host, no public URL. Needs a human with a Render account login.
- [ ] **Day 5g: Full Guardian PASS (NOT DONE)**
  - E2E ended `NEEDS_REVIEW` / `DISABLED_NO_SANDBOX`: no Docker / PHP on this
    machine, so lint + `test_runner.php` were disabled, never run on the host.
    Needs Docker + `php:8.2-cli-alpine` to verify a `COMPLETED` / `REVIVED` run.
- [ ] **Day 5h: Record and review demo video (NOT DONE)**
- [ ] **Day 5i: Dockerfile build verification (NOT DONE)**
  - Dockerfile added but never built (no Docker on this machine).
