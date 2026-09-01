# Getting Started

## Prerequisites

- **[uv](https://docs.astral.sh/uv/)** — installs Python, creates the venv, resolves the lockfile and runs commands (`brew install uv` or `curl -LsSf https://astral.sh/uv/install.sh | sh`)
- **Python 3.12** — installed *by uv* (`uv python install 3.12`); the system Python is not used
- **Node.js 20+** — only for the Allure 3 report CLI (`npx allure@3`), not for the tests

## Installation

```bash
git clone git@github.com:romasky/play-api-python.git
cd play-api-python
uv python install 3.12
uv sync              # creates .venv from uv.lock
```

## Configuration

The framework reads `.env` in the project root (git-ignored — copy `.env.example`). The defaults are also the code defaults, so it runs without any file:

```
BASE_URL=https://www.play-qa.com
REQUEST_TIMEOUT=20
```

`REQUEST_TIMEOUT` is the single httpx deadline in **seconds** (connect + read). Environment variables override `.env`:

```bash
BASE_URL=https://staging.play-qa.com uv run pytest
```

## Verifying Setup (Offline)

Run the same static gate as CI — lint, format, strict type-check — and prove that every Gherkin step resolves to exactly one step definition:

```bash
uv run ruff check . && uv run ruff format --check . && uv run mypy
uv run python tools/check_steps.py
# 94 step definitions, 181 scenarios, 1082 steps
# OK
```

> `uv run pytest --co -q` (collect-only) shows 181 items but **does not** validate step definitions — pytest-bdd 8 resolves steps at runtime, and it never reports ambiguous matches at all. `tools/check_steps.py` checks both.

## Running Tests

```bash
# All @Run scenarios (default marker filter from pyproject.toml) — ~8–10 minutes because of rate-limit pacing
uv run pytest

# Smoke tests only (17 scenarios, ~40 s)
uv run pytest -m Smoke

# Marker expressions
uv run pytest -m "Negative and Run"

# Scenarios by test-id substring (ids are snake_case scenario names)
uv run pytest -k empty_bearer
uv run pytest -k "empty_bearer or malformed_authorization"
```

> Feature-file paths (`uv run pytest features/…/X.feature`) are **not** selectable — all scenarios are bound through one `tests/test_features.py` via `scenarios("play_qa_api")`. Use `-k` / `-m`.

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
| Whole run red with `Field 'id' not found … Body: <!DOCTYPE html> … 521: Web server is down` | The origin behind Cloudflare is down — `curl https://www.play-qa.com/api/v1/health` and re-run later |
| Tests fail with 429 | Server rate limit hit — increase the sleeps in `tests/conftest.py::_rate_limit_pacing` |
| `StepDefinitionNotFoundError` at runtime | Run `uv run python tools/check_steps.py` — it names the exact feature line and keyword type |
| `LocalProtocolError: Illegal header value` | h11 refuses header values with surrounding whitespace; `client.request()` trims them — keep every HTTP call inside `play_api.api.client` |
| Allure report blank | `allure-results/` must contain `*-result.json` files; generate after a run |
