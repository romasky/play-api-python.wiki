# Project Overview

## What Is play-api-python?

**play-api-python** is a BDD API test automation framework that tests the REST API of [play-qa.com](https://www.play-qa.com) — a user management and temporary mail platform designed for QA practice.

It is the Python port of [play-api-js](https://github.com/romasky/play-api-js) (itself a port of [play-api-java](https://github.com/romasky/play-api-java)). The **feature files are copied verbatim** — the same 181 scenarios, the same expected statuses and `error.code`s — while the step layer, HTTP client, models and reporting are re-implemented on the Python stack: **pytest + pytest-bdd**, **httpx**, **pydantic 2**, **Allure 3**.

## Goals

- Provide a **complete, runnable example** of a professional API test framework in Python
- Cover all 19 testable API endpoints with positive, negative, and end-to-end scenarios (181 scenarios)
- Guard the authentication contract: absent / empty / malformed `Authorization` headers and cross-account (IDOR) attempts must always be rejected with the documented `error.code`
- Generate **rich Allure HTML reports** (Epic → Suite → SubSuite → Story) with one nested step per HTTP call, automatically published to GitHub Pages
- Show what the Python ecosystem adds: **typed pydantic contracts** for responses, `exclude_none` request builders, pytest fixtures/markers, `uv` packaging
- Serve as a **QA learning reference** for BDD, test design patterns, and API testing with pytest-bdd

## What It Tests

| Domain | Endpoints |
|---|---|
| **User Management** | Create, Get, List, Exists, Update (PUT), Patch (PATCH), Delete |
| **Authentication** | Login, Logout, Basic Auth (`GET /auth/basic`), Token Security (auth hardening of all mutating user endpoints) |
| **System** | Health check, OPTIONS |
| **Mail Service** | Create mailbox, Get mailbox, Delete mailbox, List messages, Get message, Send message |

`POST /verify-recaptcha` is intentionally out of scope — it needs a live Google reCAPTCHA token.

## Design Philosophy

### 1. Feature Files Are the Spec
The 18 `.feature` files are identical to the JS project. Step *phrasing is never changed* to suit Python — when pytest-bdd's matcher disagrees with Cucumber's (keyword typing, escaping, empty strings), the step **definition** adapts. `tools/check_steps.py` proves offline that every one of the 1 082 steps matches exactly one definition.

### 2. No Raw JSON in Steps
Request bodies are built with pydantic models in `src/play_api/models/requests.py` and serialized with `model_dump(by_alias=True, exclude_none=True)` — unset optional fields are simply absent, mirroring Java's `@JsonInclude(NON_NULL)` and JS's `JSON.parse(JSON.stringify())`. (`… with raw body "{…}"` steps exist only for deliberately malformed payloads.)

### 3. Always Get a Response Object
`httpx` never raises on 4xx/5xx, so every step receives an `httpx.Response` to assert against — like RestAssured in Java and `validateStatus: () => true` in JS.

### 4. Typed Assertions, Not Substrings
Body checks use dotted paths with own-key semantics (`src/play_api/utils/json_path.py`) or pydantic **response contracts**. Every documented 2xx shape has a contract, and `client.request()` validates each 2xx response against it automatically — the schema is checked on every call, not only where a step asks. `str(body)` / `json.dumps(body) in …` is never used — `"body"` would match inside `"body_preview"`.

### 5. Every Negative Asserts Status **and** `error.code`
A `401` alone can pass for the wrong reason (`Bearer fake_token` → `INVALID_TOKEN`, not `MISSING_TOKEN`). Each negative scenario asserts both, and the step layer can send a request with **no** `Authorization` header or with a **raw** header value.

### 6. Shared Scenario Context
`ScenarioContext` (a pytest fixture) holds all test state. Variables are local by default or global with the `_g` suffix (shared across scenarios via a session-scoped store). This enables cross-scenario flows like duplicate-email tests.

### 7. Rate Limiting is Pacing, Not Retry
An autouse fixture sleeps before scenarios in rate-limited suites, driven by their Allure labels. There is no retry-on-429 logic — failing due to rate limits exposes real capacity issues.

### 8. Single-Threaded Execution
No `pytest-xdist`. The shared context store is plain dict state — no synchronisation needed, and the server's per-IP limits leave no room for parallelism anyway.
