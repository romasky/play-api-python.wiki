# Getting Started

## Prerequisites

- **[uv](https://docs.astral.sh/uv/)** — installs Python, creates the venv, resolves the lockfile and runs commands (`brew install uv` or `curl -LsSf https://astral.sh/uv/install.sh | sh`)
- **Python 3.12** — installed *by uv* (`uv python install 3.12`, pinned in `.python-version`); the system Python is not used — always run project code through `uv run …`
- **Node.js** — only for the Allure 3 report CLI (`npx allure@3`), not for the tests (CI uses Node 22)

## Installation

```bash
git clone https://github.com/romasky/play-api-python.git
cd play-api-python
uv python install 3.12
uv sync              # creates .venv from uv.lock
```

## Configuration

The framework reads `.env` in the project root (git-ignored — copy `.env.example`). The values in `.env.example` are also the code defaults, so it runs without any file:

```
BASE_URL=https://www.play-qa.com
# single httpx deadline in SECONDS (connect + read); JS port used milliseconds
REQUEST_TIMEOUT=20

# seed code for POST /users/create-admin (published in the UI)
ADMIN_SEED_CODE=play-qa-admin
```

Environment variables override `.env`:

```bash
BASE_URL=https://staging.play-qa.com uv run pytest
```

Full list: [Configuration Reference](Configuration-Reference).

## Verifying Setup (Offline) — the Lint Gate

Run the same static gate as the CI `lint` job — lint, format, strict type-check — and prove that every Gherkin step resolves to exactly one step definition. No network needed:

```bash
uv run ruff check . && uv run ruff format --check . && uv run mypy
uv run python tools/check_steps.py
# 259 step definitions, 799 scenarios, 4131 steps
# OK (0 unused)
```

`tools/check_steps.py` exits 1 on a **missing** step, an **ambiguous** step (two definitions match — pytest-bdd would silently pick one) or a feature file **without an `@allure.label.epic` tag** (CI selects by epic, so it would never run). Definitions no feature uses are listed as `UNUSED` (informational).

> `uv run pytest --co -q` (collect-only) shows 799 items but **does not** validate step definitions — pytest-bdd 8 resolves steps at runtime, one scenario at a time, and never reports ambiguous matches. Run `tools/check_steps.py` first.

## Running Tests

```bash
# All @Run scenarios (default marker filter from pyproject.toml) — single-threaded, paced per endpoint
uv run pytest

# Smoke tests only (92 scenarios)
uv run pytest -m Smoke

# Marker expressions
uv run pytest -m "Negative and Run"

# One or more Allure epics (repeatable) — what each CI matrix job does
uv run pytest --epic Chaos_Engineering
uv run pytest --epic Webhooks --epic File_Storage

# Scenarios by test-name substring (test ids are snake_case scenario names)
uv run pytest -k "empty_bearer or malformed_authorization"
uv run pytest -k "jwt and forged"
```

The epics are `User_Lifecycle`, `Authentication`, `Administration`, `Mail_Service`, `File_Storage`, `Webhooks`, `Bug_Hunting`, `Chaos_Engineering`, `Challenges` and `System`.

> Feature-file paths (`uv run pytest features/…/X.feature`) are **not** selectable — all scenarios are bound through one `tests/test_features.py` via `scenarios("play_qa_api")`. Use `--epic`, `-m` or `-k`.

> Check the API is up before a long run: `curl https://www.play-qa.com/api/v1/health`.

## Spec Tools

```bash
# Is the live Swagger still the one the tests were written for? (network; exit 1 on drift)
uv run python tools/spec_drift.py
uv run python tools/spec_drift.py --update     # accept the live spec as the new docs/openapi.json snapshot

# Which spec operations did the runs in allure-results/ call?
uv run python tools/spec_coverage.py
uv run python tools/spec_coverage.py --min 100 # exit 1 below 100 % (what CI does)
uv run python tools/spec_coverage.py --results path/to/allure-results
```

`spec_coverage.py` prints every `NOT CALLED` operation and a summary like `79/79 spec operations called (100.0 %)`. `allure-results/` accumulates across local runs, so for an honest number run it on a fresh results directory. Details: [Spec Drift & Coverage](Spec-Drift-and-Coverage).

## Generating Allure Reports

After a run, `allure-results/` contains one JSON result file per scenario plus attachments.

```bash
npx --yes allure@3 generate allure-results -o allure-report
npx --yes allure@3 open allure-report
```

> `allure-results/categories.json` is committed and must be present. Never run pytest with `--clean-alluredir` — it would delete it.

## Common Issues

| Problem | Solution |
|---|---|
| `uv: command not found` in a non-login shell | `export PATH="/opt/homebrew/bin:$PATH"` (Homebrew) — uv-managed Pythons live in `~/.local/bin` |
| Whole run red with `Field 'id' not found … Body: <!DOCTYPE html> … 521` | The origin behind Cloudflare is down — `curl https://www.play-qa.com/api/v1/health` and re-run later |
| Tests fail with 429 | A rate-limited endpoint is called faster than its bucket refills — add or adjust its row in `play_api.pacing._BUCKETS` (pacing, never retry) |
| `StepDefinitionNotFoundError` at runtime | Run `uv run python tools/check_steps.py` — it names the exact feature line and keyword type |
| Two step phrasings collide silently | `check_steps.py` reports `AMBIGUOUS`; use the `quoted()` parser from `tests/steps/support.py` instead of `parsers.parse` |
| `LocalProtocolError: Illegal header value` | h11 refuses header values with surrounding whitespace; `client.request()` trims them — keep every HTTP call inside `play_api.api.client` (via a service) |
| `ContractViolation` in a request step | A 2xx body broke its strict contract in `models/responses/<domain>.py` — the message has the pydantic details and the body |
| `spec_coverage.py` shows < 100 % locally | Only the scenarios you ran are counted — run the full suite into a fresh `allure-results/` |
| Allure report blank | `allure-results/` must contain `*-result.json` files; generate after a run |
