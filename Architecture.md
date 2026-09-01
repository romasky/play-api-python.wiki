# Architecture

## Layer Diagram

```
Feature Files (Gherkin, verbatim from play-api-js)
        ↓  pytest-bdd (gherkin-official parser, scenarios() binding)
Step Definitions (tests/steps/*)  ←→  ScenarioContext fixture (shared state)
        ↓                                    ↓
  Request Models (pydantic)          Response Contracts (pydantic) + assert_* helpers
   models/requests.py                 models/responses.py
        ↓                                    ↑
        ↓                            utils/json_path (get_path / has_path)
  HTTP Client (httpx + one Allure sub-step per request)
   api/client.py
        ↓
   API Paths  api/paths.py
        ↓
  play-qa.com API
```

## Layer Descriptions

### Feature Files
Plain-English Gherkin scenarios, unchanged from the JS project. Feature-level tags (`@allure.label.epic/suite/subSuite`) are inherited by every scenario and drive both the Allure tree and the rate-limit pacing fixture.

### Step Definitions
Six modules under `tests/steps/`, registered as pytest plugins in `conftest.py`. Each step function:
- receives the `ctx` fixture (`ScenarioContext`) plus the parsed step arguments
- uses `parsers.parse('… "{var}" …')` for Cucumber's `{string}` and `{n:d}` for `{int}`
- calls `play_api.api.client` and saves the `httpx.Response` into `ctx`

| Module | Responsibility |
|---|---|
| `common_steps.py` | data generators, `Save …`, `Extract`, status / header / typed body-field / context assertions, `Print response` |
| `accounts_steps.py` | users, login, logout; the `auth` helper (bearer / raw / none); user-specific typed assertions |
| `mail_steps.py` | mailbox and message requests; "list items have no full body" assertion |
| `health_steps.py` | `GET /health`, with optional `X-Request-ID` |
| `basic_auth_steps.py` | `GET /auth/basic` with credentials, raw header, or no header |
| `options_steps.py` | `OPTIONS /users/options` |

**Keyword typing.** Unlike Cucumber, pytest-bdd matches a step by text *and* keyword (`And`/`But` inherit the previous keyword). Assertions are `@then`, HTTP actions `@when`/`@given`, and data-setup steps that the features use after Given *and* When/Then (`Extract`, `Generate …`, `Save …`, `Get and check status code`) use the keyword-agnostic `@step`.

### Request Models
`src/play_api/models/requests.py` — pydantic models with `extra="forbid"` and a `to_body()` method:

```python
def to_body(self) -> dict[str, Any]:
    return self.model_dump(by_alias=True, exclude_none=True)
```

`exclude_none` is the equivalent of JS's `JSON.parse(JSON.stringify(obj))` and Java's `@JsonInclude(NON_NULL)`: omitted optional fields are not sent. One model serves several verbs — `CreateUserReq` is used for POST (create), PUT (full update) and PATCH (partial update). `SendMessageReq` maps the Python field `from_` to the JSON key `from` via `Field(alias="from")`.

### Response Contracts
`src/play_api/models/responses.py` — pydantic models with `extra="allow"` (the API may add fields; the contract asserts the documented ones) and a `check()` classmethod that converts `ValidationError` into a readable `AssertionError`. Steps call the `assert_*` helpers:

```python
assert_error_code(body, "INVALID_TOKEN")        # ErrorEnvelope: success, error.code, request_id
assert_has_request_id(body)
assert_login_successful(body)                   # LoginResponse: success, access_token, user_id, email, username, expires_at
assert_user_core_fields(body)                   # UserResponse: id, email, username, profile, metadata
assert_list_items_have_no_field(body, "access_token")   # UsersListResponse
assert_messages_have_no_full_body(body)         # MessagesListResponse: body_preview only — no body / html_body / headers
```

### `utils/json_path.py`
Two functions shared by steps and contracts:
- `get_path(obj, "metadata.role")` → value or `None`, never raises (array indexes work: `"messages.0.subject"`)
- `has_path(obj, "profile.bio")` → `True` only if every segment is a real dict key / list index — so `"access_token" is absent` and `"body" is absent` are structural checks, not substring matches.

### `utils/gherkin.py`
`raw_json(text)` — Cucumber's `{string}` type unescaped `\"` inside quotes; pytest-bdd hands the step text over verbatim, so the `… with raw body "{\"email\":…}"` arguments are unescaped here before `json.loads`.

### HTTP Client
`src/play_api/api/client.py` wraps a single `httpx.Client`. Key decisions:
- httpx never raises on 4xx/5xx — all assertions run on `Response` objects
- **One function for all verbs** — `request(method, path, *, body, params, headers)`; the verb helpers are thin wrappers, so HEAD and OPTIONS get attachments too
- Each request is an `allure.step(f"{method} {path}")` — a sub-step nested inside the Gherkin step, with `Query Params`, `Request Headers`, `Request Body`, `Status` and `Response Body` attachments (allure-python has no per-step *parameters*, so small attachments replace JS's `ctx.parameter`)
- Header values are **trimmed** before sending. h11 (httpx's HTTP/1.1 layer) refuses `"Bearer "` with `LocalProtocolError: Illegal header value`; axios trimmed silently, so this reproduces exactly what the JS port put on the wire. The attachment shows the value as the step wrote it.
- `bearer_header(token)` adds the `Bearer ` prefix once and raises on `None`
- Every **2xx JSON** response is validated against its documented contract (`responses.contract_for(method, path)`) inside a nested `Contract: <Name>` sub-step — see [Models Reference](Models-Reference#every-2xx-response-is-contract-checked-automatically)

### Scenario Context
Central state store, a function-scoped fixture over a session-scoped global dict. See [Scenario Context](Scenario-Context).

### Config
`src/play_api/config.py` — `pydantic-settings` reads `.env` and the process environment (environment wins), exposing `base_url` and `request_timeout` (seconds).

## Data Flow — Example: Create User + Assert Token

```
Feature: Given Generate email and save as "email"
  → common_steps.generate_email: ctx.save("email", gen.email())

Feature: When Create user with body and save response as "createRes"
  → accounts_steps.create_user_with_body:
      CreateUserReq(email=ctx.str("email"), …, profile=ProfileReq(first_name=…)).to_body()
  → client.post(paths.USERS_CREATE, body)
     → request("POST", path, body=body)
        → with allure.step("POST /api/v1/users/create"):
             allure.attach(Request Body)
             _client.request("POST", path, json=body)
             allure.attach(Status), allure.attach(Response Body)
             with allure.step("Contract: UserResponse"): UserResponse.check(body)
  → ctx.save("createRes", response)

Feature: And Extract "access_token" from "createRes" and save as "token"
  → common_steps.extract_field: get_path(ctx.body("createRes"), "access_token") → ctx.save("token", str(value))

Feature: And Assert "token" matches regex "^usr_\d+_[a-f0-9]{32}$"
  → common_steps.assert_ctx_matches: re.search(regex, ctx.str("token"))
```
