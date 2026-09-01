# CI/CD

## GitHub Actions Workflow

File: `.github/workflows/test.yml`

### Triggers

| Trigger | Condition |
|---|---|
| `push` | Branches `main` and `develop` |
| `pull_request` | Target branch `main` |
| `schedule` | Daily at 08:00 UTC (`0 8 * * *`) |
| `workflow_dispatch` | Manual run with optional `markers` input |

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

### `test` job (ubuntu-latest)

| Step | What it does |
|---|---|
| `actions/checkout@v7` | Checks out the repo |
| `astral-sh/setup-uv@v10.0.1` (`enable-cache: true`; setup-uv has no floating major tags past v7) | Installs uv and caches the package cache |
| `uv sync --frozen` | Installs Python 3.12 (from `.python-version`) and the exact `uv.lock` set — fails if the lock is stale |
| **Lint** | `ruff check .` · `ruff format --check .` · `mypy` · `python tools/check_steps.py` — fails fast before any HTTP call |
| `actions/setup-node@v7` (Node 22) | Only for the Allure 3 CLI |
| **Run tests** | `BASE_URL=$BASE_URL uv run pytest -m "$MARKERS"` |
| **Generate Allure report** | `npx --yes allure@3 generate allure-results -o allure-report` — `if: always()`, so failed runs still get a report |
| **Upload allure-results** (`upload-artifact@v7`) | Raw JSON results as artifact `allure-results-<run_number>` — 30 day retention |
| **Prepare deploy directory** | Copies the report into `deploy-root/<run_number>/` and `deploy-root/latest/` |
| **Deploy to GitHub Pages** | `peaceiris/actions-gh-pages@v4`, single `gh-pages` push with `keep_files: true` — only on `main` |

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
| `BASE_URL` | API base URL | `https://www.play-qa.com` |

No secrets are required — the API under test has no authentication for read operations, and mutating endpoints use tokens created during the run.

---

## Runtime

A full run takes about **8–9 minutes** on a GitHub runner, dominated by rate-limit pacing (13 s × 13 Login scenarios, 2 s × 106 User_Management scenarios). The origin behind Cloudflare occasionally returns `521` for a few minutes — such a run fails with "Field … not found … Body: <!DOCTYPE html>" messages; re-run it.

---

## Artifact Retention

Raw `allure-results/` JSON files are archived as GitHub Actions artifacts for 30 days:
- download for local report generation
- combine results from multiple runs
- inspect raw JSON of failed scenarios

---

## Badge

```markdown
[![API Tests — play-qa.com](https://github.com/romasky/play-api-python/workflows/API%20Tests%20%E2%80%94%20play-qa.com/badge.svg)](https://github.com/romasky/play-api-python/actions)
```
