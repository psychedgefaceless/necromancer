# Necromancer — Demo Readiness (verified locally 2026-12-03)

> Status: **code-complete locally, NOT deployed, NOT demo-recorded.**
> All claims below are from runs on this machine on 2026-12-03 (~13:38 UTC).
> Do not present anything marked UNVERIFIED / NOT DONE as live or deployed.

## 1. Environment (verified)

| Tool | Version / result |
| --- | --- |
| Python | 3.12.3 (README asks 3.11+; badge says 3.13+, not tested on 3.13) |
| Node / npm | v24.22.1 / 10.9.4 |
| git | 2.43.0 |
| PHP CLI | **NOT INSTALLED** (`php: command not found`, no `pdo_sqlite`) |
| Docker | **NOT INSTALLED** (`docker: command not found`) |
| Repo | `Tawfeeqoh/necromancer`, branch `main`, commit `8a3a77b` |

Consequence of no Docker / no PHP: Guardian's container sandbox is
unavailable, so runtime execution is **disabled, never run on the host**
(by design, `backend/app/core/sandbox.py`). Guardian returns
`needs_review`, test status `DISABLED_NO_SANDBOX`. See §3.

## 2. What works live (verified)

### Backend tests — PASS
```
./venv/bin/python -m pytest -v
15 passed, 2 warnings in 10.56s   (first run)
15 passed, 2 warnings in 10.09s   (re-run after the UI/deployment edits below)
```
Warnings only: FastAPI/Starlette deprecation (`httpx` with `starlette.testclient`;
`HTTP_413_REQUEST_ENTITY_TOO_LARGE` → `HTTP_413_CONTENT_TOO_LARGE`). No failures.
Test files: `test_api.py` (3), `test_archaeologist.py` (1),
`test_archive_validator.py` (2), `test_patch_integrity.py` (2),
`test_sandbox_and_guardian.py` (3), `test_upload_security.py` (4).

### Frontend — PASS
```
cd frontend && npm install   # added 32 packages, exit 0
npm run lint                 # oxlint: Found 0 warnings and 0 errors (7 files, 116 rules)
npm run build                # tsc -b && vite build, exit 0
# dist/assets/index-q9_gVmac.js  272.12 kB (gzip 79.50 kB), index.html 0.45 kB
```

### Backend + frontend serving — PASS
- Backend: `http://127.0.0.1:8000/api/v1/health` → HTTP 200
  `{"status":"healthy","sandbox_available":false,"sandbox_note":"Docker CLI is not installed on this host.",...}`
- Frontend preview: `http://127.0.0.1:4173/` → HTTP 200, serves the rebuilt
  `dist/index.html` referencing `index-q9_gVmac.js`.

## 3. End-to-end smoke test — PASS with Guardian `needs_review` (real)

Run against the controlled `sample_legacy_app.zip` ONLY. No other archive
was uploaded. The original zip was never modified; the patch was applied
only to an isolated git workspace.

| Step | Result |
| --- | --- |
| Create project | 201 — id `1af30683-619a-473d-bf5b-ebe5e76fa212`, name "Sample Legacy App - E2E 2026-12-03" |
| Upload zip | 202 — upload id `bb71771b-0eaf-4c2e-897f-8c1f63e0952c`, `sample_legacy_app.zip`, 3439 bytes, SHA-256 `51579c4fddaf69acdc30b2eb0b99178e4c569b2d8b6ade65565fe3316588e670`, `ACCEPTED` |
| Start workflow | Workflow `33c6d44a-4cfe-49a3-ad3c-d1bdf55c0aea`, status `WAITING_APPROVAL`, stage `AWAITING_APPROVAL`, 6/10 stages |
| Anatomy | 6 files, PHP only, entry `login.php`, tables `users, invoices, payments`, composer PHP `>=5.4.0 <7.0.0`, 6 findings |
| Intent | "Billing and Customer Account Management System", 3 business rules; suspension rule `verified`, core intent `inferred` — do not call the inferred intent verified |
| Diagnosis | `CRITICAL` — 9 issues: 4 critical, 1 medium, 4 info (deprecated `mysql_*` in `db.php`/`login.php`, MD5 hashing, SQL injection) |
| Plan | 3 tasks; first `bfbd5ab3-4254-4560-8a70-5495bb54e3e9` "Migrate Legacy mysql_* Database Layer to Modern PDO", Phase 1: Stabilize, P0, `pending_approval` |
| Proposed patch | `11f30609-4d10-412c-844e-618189baeecf`, `proposed`, changed `db.php`, `login.php`, SHA-256 `ccf4bc0130c551f6a16c72568963defe3d0170d3ecbaa3763cf70c60ad58509c` |
| Approve ONE patch | `POST /tasks/bfbd5ab3-4254-4560-8a70-5495bb54e3e9/decision` `approved` (Duke-approved E2E approval) → patch `applied`, base `3222efa4455eda3d58b87b2519e1f85ffc264b13`, result `5adca7bfe141fb658076e4a9832064b0e013c0d8` |
| Guardian | `needs_review` — Business Rule Preservation (login.php suspension) `passed`; Container PHP Lint `db.php`/`login.php` `skipped`; Regression Test Suite `skipped`. Reason, verbatim: "Docker CLI is not installed on this host." |
| Test run | `49c49db9-4a7a-4ff8-98e5-f325a4bf282f`, status `DISABLED_NO_SANDBOX`, exit_code `null`, command `php test_runner.php` — **NOT RUN** |
| Project / workflow after approval | Project `NEEDS_REVIEW`, workflow `NEEDS_REVIEW`, stage `GUARDIAN_REVIEW`, error "Container sandbox unavailable; runtime tests disabled on host." — **NOT `REVIVED` / `COMPLETED`** |
| Dossier JSON | HTTP 200 — original `51579c4f…8e670`, revived `8f4aa0aaaef41943090d755fea95039a11b9897a4560ccf537ebf1a2be215474`, dossier seal `d2e4400391a8af04a946e67a88d76485218fc8f44ccb35f85efd70f120ae297b`, `guardian_status: needs_review`, findings `{critical:4, info:4, medium:1}`, tasks `{approved:1, planned:2}`, test_results `DISABLED_NO_SANDBOX` |
| Dossier download | JSON HTTP 200, Markdown HTTP 200 |

**Do NOT say in the demo:** "tests passed", "Guardian passed", "revived / certified",
or "sandboxed execution ran". The honest line is: *"Patch applied, Guardian
static checks passed, runtime tests disabled because there is no Docker
sandbox here — so this revival is needs_review, not certified."*

## 4. Changes made in this session (2026-12-03)

- `frontend/src/api.ts` — API base now reads `VITE_API_BASE_URL` (build-time),
  fallback `http://localhost:8000/api/v1`. No behaviour change locally.
- `frontend/src/App.tsx` — (a) removed the hard-coded `[PASS]…` Guardian
  fallback that invented test output when no test run existed; it now shows
  the real test-run output or an honest "sandbox unavailable" message;
  (b) `handleApproveTask` now handles `needs_review` explicitly instead of
  showing it as an error, and fetches the dossier in that case;
  (c) dossier is fetched/shown for `NEEDS_REVIEW` projects too, and dossier
  download buttons are enabled for them.
- `backend/Dockerfile` (new) — Python 3.12-slim + git, built from repo root.
  **Dockerfile build NOT verified** (no Docker on this machine).
- `render.yaml` (new) — Render backend (Python) + static frontend blueprint.
  Placeholders `REPLACE_WITH_DEPLOYED_BACKEND_URL` /
  `REPLACE_WITH_DEPLOYED_FRONTEND_ORIGIN` must be replaced after deploy.
- `.dockerignore` (new), `frontend/.env.example` (new, `VITE_API_BASE_URL`),
  `backend/.env.example` (updated: `CORS_ORIGINS` placeholder, no secrets).
- `frontend/package-lock.json` — regenerated by `npm install`; adds the
  missing `lucide-react` entry that was in `package.json` but absent from
  the lock, plus routine resolved-version metadata.
- `README.md` — added a Deployment section (Render + Docker, two-step
  CORS/API-URL flow, sandbox warning).
- `DEMO_READINESS.md` — this file.

No backend agent/orchestrator logic was changed. No test was faked.
`venv/`, `node_modules/`, `frontend/dist/`, `necromancer.db`, `storage/`
are git-ignored local artifacts, not committed changes.

## 5. Exact commands to start locally

```bash
cd ~/workspace/necromancer
# Backend (terminal 1) — from repo root:
./venv/bin/python -m uvicorn backend.app.main:app --host 127.0.0.1 --port 8000
# Frontend (terminal 2) — dev server:
cd frontend && npm run dev          # http://localhost:5173
# ...or serve the production build already verified:
cd frontend && npm run preview      # http://localhost:4173 (after npm run build)
# Tests:
./venv/bin/python -m pytest -v
```

## 6. Demo script — 2:30 (follow `necromancer_build_pack/docs/DEMO_SCRIPT.md`)

Use the **local** URLs above (there is no deployed URL yet). Reuse the
already-created E2E project if the servers/DB are still up, or redo §3
fresh — it takes ~30s. Pre-open the frontend and the dossier JSON.

- 0:00–0:20 Act 1 — Show `sample_legacy_app/`: `mysql_connect()` in
  `db.php`, concatenated SQL + MD5 in `login.php`, PHP `>=5.4.0 <7.0.0`.
- 0:20–1:00 Act 2 — Upload `sample_legacy_app.zip` (or show the existing
  project). Show Anatomy (6 files, `login.php`, 3 tables), Intent
  (billing system; suspension rule **verified**, core intent **inferred**),
  Diagnosis `CRITICAL`, 4 critical findings.
- 1:00–1:35 Act 3 — Plan, first task (PDO migration). Show the real diff
  (`db.php` + `login.php`), approve it on camera. Patch applied,
  commit `5adca7bf…`.
- 1:35–2:05 Act 4 — Guardian tab. **Say the honest line from §3:**
  static suspension check passed, lint/tests skipped — no Docker sandbox
  here, so `needs_review`, not passed. Show the test-run record
  `DISABLED_NO_SANDBOX`. Do not show the old hard-coded PASS text
  (removed in this session).
- 2:05–2:30 Act 5 — Dossier tab / download. Read the three hashes from §3.
  Close: "Necromancer recovers intent, repairs legacy software safely,
  verifies behaviour, and gives revived codebases a traceable new life —
  and it tells you honestly when verification could not run."

## 7. Fallback if the live demo fails

- If the backend won't start: show `pytest` output (15 passed) and the
  dossier JSON saved in this session — label it clearly as
  **pre-recorded / from the 2026-12-03 local run, project
  `1af30683-619a-473d-bf5b-ebe5e76fa212`**, not a live run.
- If Docker is still unavailable at demo time: use the §3 wording above.
  Do NOT run `php test_runner.php` on the host to "make tests pass" —
  that violates the project's own safety rule (never execute untrusted
  code on the host).
- If the frontend can't reach the backend: check `VITE_API_BASE_URL`
  (dev) / CORS origins (deployed) — see §8.

## 8. Still unverified / NOT DONE — needs a human

1. **Deploy + live smoke test (Duke).** No live host, no public URL.
   `render.yaml` is ready but untested on Render. Steps: create the
   Render backend from the blueprint, copy its URL, set the frontend's
   `VITE_API_BASE_URL` to `<backend>/api/v1`, redeploy frontend, set
   backend `CORS_ORIGINS` to the real frontend origin, redeploy backend,
   then repeat §3 against the deployed URL. Needs a Render (free) account
   login — not created, no money spent.
2. **Dockerfile build (unverified).** No Docker here; build it on a
   machine with Docker before claiming the image works:
   `docker build -f backend/Dockerfile -t necromancer-backend .`
3. **Full Guardian PASS (unverified).** Needs Docker + `php:8.2-cli-alpine`
   image so lint + `test_runner.php` actually run in a container. On a
   Docker machine the same §3 flow should end `COMPLETED` / `REVIVED`
   instead of `needs_review`. That is the single biggest demo upgrade.
4. **Demo video (not recorded).** Record the §6 script (≤2:30), review it,
   keep the §7 fallback artifacts.
5. **GitHub push (not done).** Changes in this session are local only
   (`git status` in §4). A human must review the diff and push.
6. **Remaining UI mock data (known, not fixed).** Dashboard stat cards
   (`1280 Total Scans`, `970 Items Restored`, `96% Success Rate`) and
   Recent Activity are still hard-coded placeholders, and the Guardian
   mini-cards still derive "Clean / Zero Prohibited Calls" from
   `REVIVED` status alone. Do not present those numbers as real metrics;
   fixing them is a follow-up, not a demo blocker if narrated honestly.

## 9. Evidence files (local only, not in the repo)

- `/tmp/e2e/project.json`, `upload.json`, `workflow.json`,
  `workspace_before.json`, `workspace_after.json`, `approval.json`,
  `dossier.json`, `dossier.md`, `dossier_dl.json`, `frontend.html`
- Backend log: `/tmp/necromancer_uvicorn.log`
- (These are in /tmp on this VM; re-run §3 to regenerate them.)
