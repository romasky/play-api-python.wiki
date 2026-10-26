# Configuration Reference

## `.env` File

`.env` is **git-ignored** — copy `.env.example`. The values below are also the code defaults, so the framework runs without it.

```
BASE_URL=https://www.play-qa.com
# single httpx deadline in SECONDS (connect + read); JS port used milliseconds
REQUEST_TIMEOUT=20

# seed code for POST /users/create-admin (published in the UI)
ADMIN_SEED_CODE=play-qa-admin
```

Environment variables set in the shell or CI override `.env`.

---

## Variables

| Variable | Default | Description |
|---|---|---|
| `BASE_URL` | `https://www.play-qa.com` | API base URL for all requests (paths add `/api/v1/…`). Also used by `tools/spec_drift.py` to fetch `/swagger/doc.json` and, rewritten `https` → `wss`, for the WebSocket echo |
| `REQUEST_TIMEOUT` | `20` | Single httpx deadline in **seconds** (connect + read; no separate connect timeout on purpose). Also the WebSocket open / receive timeout. Chaos timeout scenarios pass their own per-call timeout |
| `ADMIN_SEED_CODE` | `play-qa-admin` | Seed code for `POST /users/create-admin` — published on purpose in the play-qa.com UI; overridable for other deployments |

---

## How Config is Loaded

`src/play_api/config.py`:
```python
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env", extra="ignore")

    base_url: str = "https://www.play-qa.com"
    # One deadline for connect + read, in SECONDS (httpx convention). No separate connect timeout on purpose.
    request_timeout: float = 20.0
    # Published on purpose in the play-qa.com UI (RolePermissionMatrix); overridable for other deployments.
    admin_seed_code: str = "play-qa-admin"


settings = Settings()
```

`pydantic-settings` reads `.env`, then the process environment; environment values win. Field names are case-insensitive, so `BASE_URL` maps to `base_url`. Unknown keys in `.env` are ignored.

- CI: the workflow sets `BASE_URL` from the repository variable `vars.BASE_URL`, falling back to `https://www.play-qa.com`
- Local overrides: `BASE_URL=https://staging.play-qa.com uv run pytest`

---

## `pyproject.toml` — pytest options

```toml
[tool.pytest.ini_options]
testpaths = ["tests"]
pythonpath = ["src"]
bdd_features_base_dir = "features"
addopts = "-m 'Run and not Ignore and not Bug and not NotImplemented' --alluredir allure-results -p no:cacheprovider"
markers = ["Run: …", "Smoke: …", "Positive: …", "Negative: …", "Flow: …", "Ignore: …", "Bug: …", "NotImplemented: …"]
```

| Option | Why |
|---|---|
| `pythonpath = ["src"]` | `import play_api` works without installing the package |
| `bdd_features_base_dir` | `scenarios("play_qa_api")` resolves relative to `features/` |
| `-m 'Run and not …'` | Default tag filter (same as the JS project's Cucumber `tags`); a command-line `-m` overrides it |
| `--alluredir allure-results` | allure-pytest-bdd writes results next to the committed `categories.json` |
| `-p no:cacheprovider` | No `.pytest_cache` noise |
| `markers` | Registered so tag-derived marks (`Run`, `Smoke`, …) do not trigger unknown-mark warnings |

Never add `--clean-alluredir` — it deletes `categories.json`.

---

## `--epic` — Select by Allure Epic

Defined in `tests/conftest.py` (`pytest_addoption` + `pytest_collection_modifyitems`):

```bash
uv run pytest --epic Chaos_Engineering
uv run pytest --epic Mail_Service --epic Bug_Hunting --epic Chaos_Engineering   # repeatable
```

Keeps only scenarios whose `@allure.label.epic:` label is one of the given values; the rest are reported as deselected. It combines with `-m` and `-k`. This is what each CI matrix job runs; valid epics are `User_Lifecycle`, `Authentication`, `Administration`, `Mail_Service`, `File_Storage`, `Webhooks`, `Bug_Hunting`, `Chaos_Engineering`, `Challenges`, `System`.

---

## `pyproject.toml` — ruff and mypy

| Tool | Settings |
|---|---|
| `ruff` | `line-length = 120`, `target-version = "py312"`, rules `E W F I UP B SIM RUF` (ambiguous-unicode `RUF001–003` ignored — docstrings use `→` and `—` on purpose). Gherkin step strings longer than 120 chars get `# noqa: E501` rather than being wrapped |
| `mypy` | `strict = true` over `src`, `tests`, `tools`, with the `pydantic.mypy` plugin; step functions may stay unannotated (`disallow_untyped_defs = false`, …); `allure`, `allure_commons`, `pytest_bdd` have no stubs (`ignore_missing_imports`) |

---

## `tests/conftest.py` — tag hook

```python
ALLURE_LABEL_PREFIX = "allure.label."


def pytest_bdd_apply_tag(tag: str, function):
    if tag.startswith(ALLURE_LABEL_PREFIX):
        name, _, value = tag.removeprefix(ALLURE_LABEL_PREFIX).partition(":")
        return pytest.mark.allure_label(value, label_type=name)(function)
    return None  # default: pytest.mark.<tag>
```

`allure-pytest-bdd` does not parse `@allure.label.*` Gherkin tags itself (it only reads `allure_label` markers) — this hook bridges the gap, and `--epic` reads the same markers.

---

## `allure.config.js`

```js
module.exports = {
  plugins: ["awesome"],
};
```
Selects the Allure 3 "Awesome" UI for `npx allure@3 generate`.

---

## `allure-results/categories.json`

Committed and required for report generation. `.gitignore`:

```
allure-results/*
!allure-results/categories.json
```

`.venv/`, `__pycache__/`, `.pytest_cache/`, `allure-report/`, `reports/` and `.env` are git-ignored as well; `uv.lock` is committed.
