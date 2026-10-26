# CI/CD

## GitHub Actions Workflow

File: `.github/workflows/test.yml` — workflow name **API Tests — play-qa.com**.

### Triggers

| Trigger | Condition |
|---|---|
| `push` | Branches `main` and `develop` |
| `pull_request` | Target branch `main` |
| `schedule` | Daily at 08:00 UTC (`0 8 * * *`) |
| `workflow_dispatch` | Manual run with optional `markers` input |

### Pipeline

```mermaid
flowchart LR
    L[lint] --> T["test (matrix × 6)"] --> R[report]
    D[spec-drift]
```

`spec-drift` runs in parallel and independently: it does not block the tests, but a drift fails the workflow.

---

## Workflow-Level Environment

```yaml
env:
  MARKERS: ${{ github.event.inputs.markers || 'Run and not Ignore and not Bug and not NotImplemented' }}
  BASE_URL: ${{ vars.BASE_URL || 'https://www.play-qa.com' }}
```

The `workflow_dispatch` input is passed **through an environment variable** and used as `uv run pytest -m "$MARKERS"` — it is never interpolated into the shell script itself, so a marker expression cannot inject shell code.

### Manual Run

In the GitHub Actions UI you can trigger a run with a custom pytest marker expression:

```
markers: Smoke
markers: Negative and Run
markers: Run and Flow
```

Default when not specified: `Run and not Ignore and not Bug and not NotImplemented`.

---

## Jobs

All jobs run on `ubuntu-latest` and install with `actions/checkout@v7` → `astral-sh/setup-uv@v10.0.1` (`enable-cache: true`; setup-uv publishes no floating major tag past v7, so the exact release is pinned) → `uv sync --frozen` (Python 3.12 from `.python-version` and the exact `uv.lock` set — fails if the lock is stale).

### `lint`

| Step | What it does |
|---|---|
| **Lint + type-check + offline step coverage** | `ruff check .` · `ruff format --check .` · `mypy` · `python tools/check_steps.py` — fails fast before any HTTP call |
| **Every Allure epic is in the test matrix** | For every `allure.label.epic:X` found in `features/`, greps the workflow for `--epic X`; fails with `epic X is not in the test matrix` otherwise — a missing epic would silently drop its scenarios from CI |

### `spec-drift`

`uv run python tools/spec_drift.py` — compares the live Swagger (`/swagger/doc.json`) with the committed `docs/openapi.json` and exits 1 on any new / removed operation or changed response code. When it fails: update features, contracts and `docs/API_REFERENCE.md`, then accept the spec with `--update`. See [Spec Drift & Coverage](Spec-Drift-and-Coverage).

### `test` — matrix of 6 epic groups (`needs: lint`)

| Group | Selection |
|---|---|
| `users` | `--epic User_Lifecycle` |
| `auth` | `--epic Authentication` |
| `admin-challenges-system` | `--epic Administration --epic Challenges --epic System` |
| `files` | `--epic File_Storage` |
| `webhooks` | `--epic Webhooks` |
| `mail-bugs-chaos` | `--epic Mail_Service --epic Bug_Hunting --epic Chaos_Engineering` |

**Timing.** The first matrix run (PR #1, 2026-10-26) took **7 min 43 s** wall time — the Authentication group (paced `/login` and `/jwt/login`) is the long pole at ≈ 7 min; the same 799 scenarios take ≈ 21 min serially on one machine.

**Why one runner per group.** The server's rate limits are per-IP token buckets, and every runner has its own IP — hence its own buckets. The suite is paced per endpoint, so wall time is dominated by `/login`, `/jwt/login`, uploads and inbox creation; splitting by epic gives each group its own budget. Inside a job the run stays single-threaded (no `pytest-xdist`). `fail-fast: false` lets every group finish.

| Step | What it does |
|---|---|
| **Run tests (`<group>`)** | `uv run pytest -m "$MARKERS" <epics> \|\| [ $? -eq 5 ]` — exit code 5 ("no tests collected") is accepted, because a custom marker expression may select nothing in one group |
| **Upload allure-results** (`upload-artifact@v7`, `if: always()`) | Artifact `allure-results-<group>-<run_attempt>`, 30 day retention |

### `report` (`needs: test`, `if: always() && needs.test.result != 'skipped'`)

Runs even when tests failed; skipped only when `lint` failed and no tests ran.

| Step | What it does |
|---|---|
| `actions/checkout@v7` | Brings the committed `allure-results/categories.json` |
| `actions/download-artifact@v7` | `pattern: allure-results-*` (every attempt of every group), `merge-multiple: true` → one merged `allure-results/` |
| **Spec coverage** | `uv run python tools/spec_coverage.py --min 100` — fails unless every Swagger operation was called. Only when `MARKERS` is the default expression (a Smoke run cannot cover everything) |
| `actions/setup-node@v7` (Node 22) | Only for the Allure 3 CLI |
| **Generate Allure report** (`if: always()`) | `npx --yes allure@3 generate allure-results -o allure-report` |
| **Upload merged allure-results** | Artifact `allure-merged-<run_number>-<run_attempt>`, 30 day retention |
| **Prepare deploy directory** (main only) | Copies the report into `deploy-root/<run_number>/` and `deploy-root/latest/` |
| **Deploy to GitHub Pages** (main only) | `peaceiris/actions-gh-pages@v4`, `publish_branch: gh-pages`, `keep_files: true` — earlier run folders stay |

**Why `run_attempt` in the artifact names (re-run safety).** A re-run is a new attempt of the *same* workflow run; an artifact name can be uploaded only once per run, so every per-group name carries `-<run_attempt>`. The report job downloads **all** `allure-results-*` artifacts: after *Re-run failed jobs* the groups that passed keep their attempt-1 artifact and are still included, while a re-run group contributes both attempts — Allure result files have unique names, so the earlier attempt shows up as a retry rather than overwriting anything. The merged artifact is named `allure-merged-…`, deliberately outside the download pattern, so it is never merged back into a report.

### Permissions

```yaml
permissions:
  contents: write   # push to gh-pages
  pages: write
  id-token: write
```

---

## Environment Variables in CI

Set `BASE_URL` as a repository variable (`Settings → Secrets and variables → Actions → Variables`) to point CI at another environment:

| Variable | Purpose | Default |
|---|---|---|
| `BASE_URL` | API base URL (tests and `spec_drift.py`) | `https://www.play-qa.com` |

No secrets are required — read endpoints are public, mutating endpoints use tokens created during the run, and the admin seed code is published in the play-qa.com UI (default in `config.py`).

---

## Reports and Artifacts

- Report for every run on `main`: `https://romasky.github.io/play-api-python/<run_number>/`; the newest at [/latest/](https://romasky.github.io/play-api-python/latest/)
- Raw per-group results (`allure-results-<group>-<attempt>`) and the merged set (`allure-merged-<run>-<attempt>`) are kept for 30 days — download them to regenerate a report locally, or to run `tools/spec_coverage.py --results <dir>`
- The origin behind Cloudflare occasionally returns `521` for a few minutes — such a run fails with "Field … not found … Body: <!DOCTYPE html>" messages; re-run it

---

## Badge

```markdown
[![API Tests — play-qa.com](https://github.com/romasky/play-api-python/workflows/API%20Tests%20%E2%80%94%20play-qa.com/badge.svg)](https://github.com/romasky/play-api-python/actions)
```
