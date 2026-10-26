# Project Overview

## What Is play-api-python?

**play-api-python** is a BDD API test automation framework for the REST API of [play-qa.com](https://www.play-qa.com) — a QA practice platform with user management, several authentication schemes, temporary mail, file storage, webhooks, an intentionally buggy API, chaos endpoints and guided challenges.

The stack is **pytest + pytest-bdd** for BDD, **httpx2** (the maintained `httpx` fork) for HTTP, **websockets** for the one WebSocket endpoint, **pydantic 2** for request models and strict response contracts, **pydantic-settings** for configuration, **uv** for packaging and **Allure 3** for reporting.

It started as a 1:1 Python port of [play-api-js](https://github.com/romasky/play-api-js) (181 scenarios in 18 feature files) and has since been extended to the whole Swagger spec: **799 scenarios in 45 feature files, 79/79 spec operations called**.

## Goals

- Provide a **complete, runnable example** of a professional API test framework in Python
- **Call every operation of the Swagger spec** (`https://play-qa.com/swagger/doc.json`, snapshot `docs/openapi.json`) with positive, negative and end-to-end scenarios — and *prove* it: `tools/spec_coverage.py` maps the run's HTTP calls onto the spec, CI fails below 100 %
- **Notice API changes early**: `tools/spec_drift.py` diffs the live Swagger against the committed snapshot on every CI run
- Guard the security contract: absent / empty / malformed `Authorization` headers, cross-account writes (401 vs 403), forged and tampered JWTs, admin scoping, upload type sniffing, webhook HMAC signatures — always asserted with the documented `error.code`
- Generate **rich Allure reports** (Epic → Suite → SubSuite → Story) with one nested sub-step per HTTP call, published to GitHub Pages
- Use the Python ecosystem well: typed pydantic contracts, pytest fixtures and markers, `uv`, `ruff` + strict `mypy` as a CI gate
- Serve as a **QA learning reference** for BDD, test design patterns and API testing with pytest-bdd

## What It Tests

Every feature file carries an `@allure.label.epic` tag; the epic is also the unit of selection (`--epic`) and of CI parallelism.

| Epic | Endpoints | Scenarios |
|---|---|---|
| **User_Lifecycle** | `/users/create · list · get · exists · options · update · patch · delete` | 189 |
| **Authentication** | `/login`, `/users/logout`, `/auth/basic`, `/jwt/login · me · refresh · decode`, `/store/login` | 128 |
| **Chaos_Engineering** | `/chaos/cache · delay · timeout · echo · flaky · gzip · redirect · status` | 109 |
| **Mail_Service** | `/mail/create · {token} · messages · send · send-to` | 95 |
| **Bug_Hunting** | `/buggy · items · cart/total · schedule`, `/bug-reports` | 79 |
| **Administration** | `/users/create-admin`, `/admin/stats · users · users/{id} · users/{id}/role` | 55 |
| **Challenges** | `/challenges`, `progress`, `{id}/hints · hints/reveal · start · verify` | 39 |
| **Webhooks** | `/webhooks/inbox · {token} · events · events/{id}`, `/webhooks/in/{ingest_token}` | 39 |
| **File_Storage** | `/files/upload`, `/files`, `/files/{id}`, `/files/{id}/download` | 38 |
| **System** | `/health`, `/openapi.*`, `/postman/*`, `/sse/progress`, `/ws/echo`, `/verify-recaptcha` | 28 |
| **Total** | 79 Swagger operations | **799** |

Details per area: [API Domains](API-Domains). Per-file counts: [Feature Files & Coverage](Feature-Files-and-Coverage).

## Design Philosophy

### 1. The Spec Is the Live API + Swagger
The 45 `.feature` files are the executable specification, and their expectations come from two sources: the Swagger spec (snapshot in `docs/openapi.json`) and the behaviour of the **live** API, verified call by call and recorded in `docs/API_REFERENCE.md` (e.g. another user's valid token on PUT/PATCH/DELETE → `403 FORBIDDEN`, unrouted methods → `404 page not found`, never 405). Step *phrasing is never changed* to suit the implementation — the step **definition** adapts. `tools/check_steps.py` proves offline that every one of the 4 131 rendered steps matches exactly one of the 259 step definitions.

### 2. Three Layers: Steps → Services → Client
- **Steps** (`tests/steps/*_steps.py`) translate Gherkin into calls and assertions — thin, no paths, no transport.
- **Services** (`src/play_api/services/<domain>.py`) take plain values (never `ctx`), call the client with paths from `api/paths.py` and request models, and return the `httpx.Response` untouched — no assertions.
- **Client** (`src/play_api/api/client.py`) is the one HTTP choke point: Allure sub-step, attachments, pacing, header trimming and the automatic 2xx contract check.

See [Architecture](Architecture).

### 3. Every Negative Asserts Status **and** `error.code`
A `401` alone can pass for the wrong reason (`Bearer fake_token` → `INVALID_TOKEN`, not `MISSING_TOKEN`). Every negative scenario asserts both. The only exceptions are responses that have no error envelope: `GET /auth/basic`, HEAD/GET `/users/exists/:id`, `/verify-recaptcha` (`{success, error:<string>}`), unrouted methods (`404 page not found`) and Cloudflare-replaced 502/504/52x pages.

### 4. Strict Typed Contracts, Not Substrings
Every documented 2xx JSON shape has a pydantic contract (`models/responses/<domain>.py`), and `client.request()` validates **every 2xx body** against it automatically — the schema is checked on every call, not only where a step asks. Contracts are **strict** (`"900"` is not an int, `"true"` is not a bool) and list only always-present fields (`extra="allow"`). Other body checks use dotted paths with own-key semantics (`utils/json_path.py`) or the generic checks in `play_api.assertions` — never substring matching on a dumped body.

### 5. Rate Limits Are Paced, Never Retried
The server runs a per-IP token bucket per endpoint and its 429 responses carry no `Retry-After`. `play_api.pacing` spaces calls to each bucket at its refill rate, so a bucket can never drain and scenarios that touch no limited endpoint never wait. There is no retry-on-429 logic and no 429 scenarios (they would drain the shared buckets). See [Rate Limiting & Pacing](Rate-Limiting-and-Pacing).

### 6. Self-Cleaning
Anything a scenario creates against a server-side quota is torn down after the scenario, pass or fail: file uploads and webhook inboxes (via `save_created`, which registers the delete even when the 201 body breaks its contract) and WebSocket sessions (via `ctx.defer`). The `ctx` fixture runs the deferred actions LIFO and reports failures as warnings.

### 7. No Raw JSON in Steps
Request bodies are pydantic models (`models/requests.py`) or ready-made bodies from `models/factories.py`, serialised with `model_dump(by_alias=True, exclude_none=True)` — unset optional fields are absent, never `null`. `… with raw body "{…}"` steps exist only for deliberately broken payloads.

### 8. Shared Scenario Context
`ScenarioContext` (a pytest fixture) holds all test state. Keys are local by default or global with the `_g` suffix; `${key}` placeholders are rendered into queries, raw bodies and headers. Rate-limited credentials that many scenarios only *need* (a JWT pair) are created once per run in the global store (`jwt_session.py`). See [Scenario Context](Scenario-Context).

### 9. Single-Threaded per Runner, Parallel per IP
No `pytest-xdist` — the context store is plain dict state and the rate limits are per IP. Parallelism comes from the CI matrix instead: six jobs, each on its own runner (its own IP and rate-limit budget), merged into one report. See [CI/CD](CI-CD).
