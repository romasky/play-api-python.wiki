# Project Structure

```
play-api-python/
├── pyproject.toml                      # uv dependency group + pytest config (markers, default -m filter, --alluredir), ruff, mypy
├── uv.lock                             # locked dependency set (CI: uv sync --frozen)
├── .python-version                     # 3.12
├── allure.config.js                    # Allure 3 "awesome" UI plugin
├── .env.example                        # BASE_URL, REQUEST_TIMEOUT, ADMIN_SEED_CODE — copy to .env (git-ignored)
├── CLAUDE.md                           # agent entry point: decisions, conventions, live-API facts, pitfalls
├── README.md
│
├── .github/workflows/test.yml          # lint → test matrix (6 epic groups) → report (merge, coverage, Allure, Pages); spec-drift
│
├── allure-results/
│   └── categories.json                 # Allure failure categories (committed)
│
├── docs/
│   ├── API_REFERENCE.md                # API contract incl. live-verified behaviour — ground truth for expectations
│   └── openapi.json                    # Swagger snapshot the expectations were written against (79 operations)
│
├── tools/
│   ├── _spec.py                        # shared: load docs/openapi.json, iterate (METHOD, path, operation)
│   ├── check_steps.py                  # offline: step ↔ exactly one definition, every feature has an epic, unused defs
│   ├── spec_drift.py                   # live Swagger vs snapshot: new / removed operations, changed response codes
│   └── spec_coverage.py                # which spec operations a run called (reads allure-results/)
│
├── src/play_api/
│   ├── config.py                       # Settings (pydantic-settings): base_url, request_timeout, admin_seed_code
│   ├── context.py                      # ScenarioContext — save/get/require/opt/str/render/response/body, _g/_l, defer()
│   ├── pacing.py                       # per-endpoint throttle (refill interval per server-side bucket)
│   ├── jwt_session.py                  # run-wide shared JWT session in the _g store
│   ├── timing.py                       # timed(call) → Outcome(response | TimeoutException, seconds)
│   ├── assertions.py                   # generic typed checks: ordering, every item, pages, Link, SSE, JWT claims, CF pages
│   ├── api/
│   │   ├── paths.py                    # all endpoint paths (constants + functions, API_DOCUMENTS name → path)
│   │   ├── client.py                   # request() / stream() — the only HTTP choke point; RawJson, ContractViolation
│   │   └── auth.py                     # header builders: bearer / raw / none / basic
│   ├── services/                       # one module per API domain — plain values in, httpx.Response out
│   │   ├── users.py · admin.py · login.py · jwt.py
│   │   ├── mail.py · files.py · webhooks.py · bug_reports.py · buggy.py
│   │   ├── chaos.py · challenges.py · system.py · docs.py
│   │   └── realtime.py                 # SSE (sse_progress) + WebSocket (ws_connect → WsSession)
│   ├── models/
│   │   ├── requests.py                 # pydantic request bodies (Body.to_body()): CreateUserReq, JwtLoginReq, CartReq, …
│   │   ├── factories.py                # ready-made bodies: minimal_user, admin, user_from_context, bug_report, cart, …
│   │   └── responses/
│   │       ├── __init__.py             # contract_for(method, path) — the registry over every domain's CONTRACTS_2XX
│   │       ├── base.py                 # Contract (strict), ErrorEnvelope, assert_error_code, entry()
│   │       └── users.py · admin.py · auth.py · mail.py · files.py · webhooks.py
│   │           bug_reports.py · buggy.py · challenges.py · chaos.py · system.py
│   └── utils/
│       ├── generator.py                # random data with the API's exact shapes (Faker for names/text, unique_country)
│       ├── json_path.py                # get_path / has_path — typed dotted-path body checks
│       ├── gherkin.py                  # raw_json(), unescape_quotes(), query_pairs()
│       ├── lookup.py                   # choose(table, name, what) — "unknown X, expected one of …"
│       ├── jwt_tools.py                # craft(kind, genuine): forged / malformed JWTs, stdlib only
│       ├── samples.py                  # in-memory upload files (PNG, PDF, fake PNG, .exe, size boundaries …)
│       └── webhook_sign.py             # X-PlayQA-Signature (HMAC-SHA256, t=…,v1=…)
│
├── tests/
│   ├── conftest.py                     # step-module plugins, ctx fixture (runs cleanups), tag → allure_label hook, --epic
│   ├── test_features.py                # scenarios("play_qa_api") — binds every feature file
│   └── steps/
│       ├── support.py                  # quoted() parser, bearer()/raw_header(), save_created(), route_call()
│       ├── common_steps.py             # data generation, Extract/Save, status / header / typed field / context asserts
│       ├── accounts_steps.py           # users + create-admin, login, logout; "a user with token …" setup steps
│       ├── admin_steps.py              # /admin/* — stats, users list, role change, delete
│       ├── auth_steps.py               # Basic auth, JWT (login/me/refresh/decode, shared session), store login
│       ├── mail_steps.py               # mailboxes, messages, send, send-to (SMTP simulator)
│       ├── files_steps.py              # upload, list, metadata, download, delete
│       ├── webhooks_steps.py           # inboxes, ingest, events, signatures
│       ├── bug_reports_steps.py        # bug reports
│       ├── buggy_steps.py              # the intentionally buggy API
│       ├── chaos_steps.py              # cache, delay/timeout, echo, flaky, gzip, redirect, status
│       ├── challenges_steps.py         # challenges, hints, start, verify
│       ├── system_steps.py             # health, OPTIONS, API documents, reCAPTCHA
│       └── realtime_steps.py           # SSE progress, WebSocket echo
│
└── features/play_qa_api/               # 45 feature files — the executable specification
```

## Feature Files

45 files in `features/play_qa_api/`, grouped by epic:

| Epic | Feature files |
|---|---|
| User_Lifecycle | `CreateUserTests`, `ListUsersTests`, `ListUsersQueryTests`, `GetUserTests`, `OptionalAuthReadTests`, `UserExistsTests`, `OptionsTests`, `UpdateUserTests`, `PatchUserTests`, `DeleteUserTests` |
| Authentication | `LoginTests`, `LogoutTests`, `TokenSecurityTests`, `BasicAuthTests`, `JwtLoginTests`, `JwtMeTests`, `JwtRefreshTests`, `JwtDecodeTests`, `StoreLoginTests` |
| Administration | `CreateAdminTests`, `AdminTests` |
| Mail_Service | `MailboxCreateTests`, `MailboxGetTests`, `MailboxDeleteTests`, `MailMessagesTests`, `MailSendTests`, `MailSendToTests` |
| File_Storage | `FileUploadTests`, `FileAccessTests` |
| Webhooks | `WebhookInboxTests`, `WebhookCaptureTests` |
| Bug_Hunting | `BuggyApiTests`, `BugReportTests` |
| Chaos_Engineering | `ChaosCacheTests`, `ChaosTimingTests`, `ChaosEchoTests`, `ChaosFlakyTests`, `ChaosTransportTests`, `ChaosStatusTests` |
| Challenges | `ChallengesTests`, `ChallengeFlowTests` |
| System | `HealthTests`, `ApiDocsTests`, `RealtimeTests`, `RecaptchaTests` |

Scenario counts per file: [Feature Files & Coverage](Feature-Files-and-Coverage).

## Key Files Explained

### `pyproject.toml`
Dependencies live in the `dev` dependency group (the project itself has no runtime deps). The `[tool.pytest.ini_options]` block sets `pythonpath = ["src"]`, `bdd_features_base_dir = "features"`, registers the markers (`Run`, `Smoke`, `Positive`, `Negative`, `Flow`, `Ignore`, `Bug`, `NotImplemented`) and the default `addopts`:

```
-m 'Run and not Ignore and not Bug and not NotImplemented' --alluredir allure-results -p no:cacheprovider
```

A command-line `-m` overrides it. `ruff` (line length 120) and `mypy` (strict, `pydantic.mypy` plugin, over `src`, `tests`, `tools`) are configured here too. See [Configuration Reference](Configuration-Reference).

### `tests/conftest.py`
1. `pytest_plugins = [...]` — the 13 step modules, so every step is visible to all features (also the authoritative list `tools/check_steps.py` imports)
2. `global_ctx` (session-scoped dict) and `ctx` (function-scoped `ScenarioContext`) fixtures — `ctx` runs the scenario's deferred cleanups after it, pass or fail, and turns cleanup errors into warnings
3. `pytest_bdd_apply_tag` hook — turns `@allure.label.epic:X` into `pytest.mark.allure_label("X", label_type="epic")`; all other tags become plain `pytest.mark.<tag>`
4. `--epic` option + `pytest_collection_modifyitems` — keeps only scenarios whose Allure epic label is one of the given values

Rate-limit pacing is **not** in `conftest.py` any more — it is per endpoint, in `play_api.pacing`, called by the client.

### `tests/test_features.py`
`from pytest_bdd import scenarios; scenarios("play_qa_api")`. Every feature under `features/play_qa_api/` becomes a test function named after its scenario (outline rows are parametrized).

### `tests/steps/support.py`
Shared step plumbing: the quote-safe `quoted()` parser, `bearer()` / `raw_header()` header helpers, `save_created()` (create + cleanup registration) and `route_call()` (named-route dispatch for auth-matrix outlines). See [Architecture](Architecture#step-support-helpers-testsstepssupportpy).

### `src/play_api/api/paths.py`
Single source of truth for all API paths under `BASE = "/api/v1"`. Static paths are constants, parameterised ones are functions:

```python
def bug_report(report_id: str) -> str:
    return f"{BASE}/bug-reports/{report_id}"
```

### `src/play_api/api/client.py`
One module-level `httpx.Client(base_url, timeout)`. `request()` is the only place an HTTP call is made (`stream()` is its streaming twin); `get/post/put/patch/delete/options` are thin wrappers. See [Architecture](Architecture#http-client-srcplay_apiapiclientpy).

### `docs/openapi.json` and `tools/`
The Swagger snapshot the expectations were written against. `tools/_spec.py` loads it for `spec_drift.py` (live vs snapshot) and `spec_coverage.py` (spec vs the run's Allure results). See [Spec Drift & Coverage](Spec-Drift-and-Coverage).

### `allure-results/categories.json`
Committed and kept in `allure-results/` for report generation. `.gitignore` excludes everything else in that directory.
