# Configuration Reference

## `.env` File

`.env` is **git-ignored** — copy `.env.example`. The values below are also the code defaults, so the framework runs without it.

```
BASE_URL=https://www.play-qa.com
REQUEST_TIMEOUT=20
```

Environment variables set in the shell or CI override `.env`.

---

## Variables

| Variable | Default | Description |
|---|---|---|
| `BASE_URL` | `https://www.play-qa.com` | API base URL for all requests |
| `REQUEST_TIMEOUT` | `20` | Single httpx deadline in **seconds** (connect + read). The JS port used milliseconds (`20000`) |

---

## How Config is Loaded

`src/play_api/config.py`:
```python
from pydantic_settings import BaseSettings, SettingsConfigDict

class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env", extra="ignore")
    base_url: str = "https://www.play-qa.com"
    request_timeout: float = 20.0

settings = Settings()
```

`pydantic-settings` reads `.env`, then the process environment; environment values win. Field names are case-insensitive, so `BASE_URL` maps to `base_url`.

- CI repo variables override `.env` automatically
- Local overrides: `BASE_URL=http://localhost:8080 uv run pytest`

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
| `-m 'Run and not …'` | Same default filter as `cucumber.js`; a command-line `-m` overrides it |
| `--alluredir allure-results` | allure-pytest-bdd writes results next to the committed `categories.json` |
| `-p no:cacheprovider` | no `.pytest_cache` noise |
| `markers` | registered so tag-derived marks (`Run`, `Smoke`, …) do not trigger unknown-mark warnings |

Never add `--clean-alluredir` — it deletes `categories.json`.

---

## `tests/conftest.py` — tag hook

```python
def pytest_bdd_apply_tag(tag: str, function):
    if tag.startswith("allure.label."):
        name, _, value = tag.removeprefix("allure.label.").partition(":")
        return pytest.mark.allure_label(value, label_type=name)(function)
    return None   # default: pytest.mark.<tag>
```

`allure-pytest-bdd` does not parse `@allure.label.*` Gherkin tags itself (it only reads `allure_label` markers) — this hook bridges the gap.

---

## `allure.config.js`

```js
module.exports = { plugins: ["awesome"] };
```
Selects the Allure 3 "Awesome" UI for `npx allure@3 generate`.

---

## `allure-results/categories.json`

Committed and required for report generation. `.gitignore`:

```
allure-results/*
!allure-results/categories.json
```

`.venv/`, `allure-report/`, `reports/`, `.env` and Python caches are git-ignored as well; `uv.lock` is committed.
