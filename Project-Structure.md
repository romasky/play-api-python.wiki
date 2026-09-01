# Project Structure

```
play-api-python/
├── pyproject.toml                      # uv dependency groups + pytest config (markers, default -m filter, --alluredir)
├── uv.lock                             # locked dependency set (CI: uv sync --frozen)
├── .python-version                     # 3.12
├── allure.config.js                    # Allure 3 "awesome" UI plugin
├── .env.example                        # BASE_URL, REQUEST_TIMEOUT — copy to .env (git-ignored)
├── CLAUDE.md                           # agent entry point: decisions, conventions, pitfalls
├── README.md
│
├── .github/workflows/test.yml          # GitHub Actions CI pipeline
│
├── allure-results/
│   └── categories.json                 # Allure failure categories (committed)
│
├── docs/API_REFERENCE.md               # API contract — error codes, validation rules
├── tools/check_steps.py                # offline: every feature step ↔ exactly one step definition
│
├── src/play_api/
│   ├── config.py                       # Settings (pydantic-settings): base_url, request_timeout
│   ├── context.py                      # ScenarioContext — save / get / opt / str / response / body, _g/_l scoping
│   ├── api/
│   │   ├── paths.py                    # All endpoint paths (constants + functions)
│   │   └── client.py                   # httpx wrapper — single request() with Allure step + attachments
│   ├── models/
│   │   ├── requests.py                 # CreateUserReq (+ Profile/Contacts/Address/Employment/Settings), LoginReq, CreateMailboxReq, SendMessageReq
│   │   └── responses.py                # pydantic contracts for every 2xx shape + contract_for() registry + assert_* helpers
│   └── utils/
│       ├── generator.py                # Test data — Faker for names/text, random alnum for unique/shaped fields
│       ├── json_path.py                # get_path / has_path — typed dotted-path body checks
│       └── gherkin.py                  # raw_json() — unescapes `… with raw body "{…}"` step arguments
│
├── tests/
│   ├── conftest.py                     # step-module plugins, ctx fixtures, @allure.label.* → allure_label hook, rate-limit pacing
│   ├── test_features.py                # scenarios("play_qa_api") — binds every feature file
│   └── steps/
│       ├── common_steps.py             # Data generation, Extract, typed field/header/status assertions, debug
│       ├── accounts_steps.py           # Users + login + logout (bearer / raw / no-auth variants)
│       ├── mail_steps.py               # Mailbox + message steps
│       ├── health_steps.py             # Health check steps
│       ├── basic_auth_steps.py         # GET /auth/basic steps
│       └── options_steps.py            # OPTIONS endpoint step
│
└── features/play_qa_api/               # 18 feature files — copied verbatim from play-api-js
    ├── CreateUserTests.feature … MailMessagesTests.feature
```

## Key Files Explained

### `pyproject.toml`
Dependencies live in the `dev` dependency group (the project itself has no runtime deps). The `[tool.pytest.ini_options]` block sets `pythonpath = ["src"]`, `bdd_features_base_dir = "features"`, registers the markers (`Run`, `Smoke`, `Positive`, `Negative`, `Flow`, `Ignore`, `Bug`, `NotImplemented`) and the default `addopts`:

```
-m 'Run and not Ignore and not Bug and not NotImplemented' --alluredir allure-results -p no:cacheprovider
```

— the same default filter as `cucumber.js` in the JS project. A command-line `-m` overrides it.

### `tests/conftest.py`
Four responsibilities:
1. `pytest_plugins = ["tests.steps.common_steps", …]` — registers every step module so its steps are visible to all features
2. `global_ctx` (session-scoped dict) and `ctx` (function-scoped `ScenarioContext`) fixtures
3. `pytest_bdd_apply_tag` hook — turns `@allure.label.epic:X` into `pytest.mark.allure_label("X", label_type="epic")`; all other tags become plain `pytest.mark.<tag>`
4. `_rate_limit_pacing` autouse fixture — sleeps 13 s for `subSuite:Login`, 2 s for `suite:User_Management`

### `tests/test_features.py`
Two lines: `from pytest_bdd import scenarios; scenarios("play_qa_api")`. Every feature under `features/play_qa_api/` becomes a test function named after its scenario (outline rows are parametrized).

### `src/play_api/api/paths.py`
Single source of truth for all API paths. Static paths are constants; parameterised ones are functions:
```python
def users_get(user_id: str) -> str:
    return f"{BASE}/users/get/{user_id}"
```

### `src/play_api/api/client.py`
One module-level `httpx.Client(base_url, timeout)`. `request(method, path, *, body, params, headers)` is the only place an HTTP call is made: one Allure sub-step per call with `Query Params` / `Request Headers` / `Request Body` / `Status` / `Response Body` attachments. `post/get/put/patch/delete/head/options` are thin wrappers. `bearer_header(token)` adds the `Bearer ` prefix once and raises on `None`.

### `tools/check_steps.py`
Renders every scenario (outline rows included) with pytest-bdd's own parser and matches each step against the registered definitions, honouring keyword typing. Exit code 1 on any missing or ambiguous step. Run it before every live run.

### `allure-results/categories.json`
Committed and kept in `allure-results/` for report generation; identical to the JS project. `.gitignore` excludes everything else in that directory.
