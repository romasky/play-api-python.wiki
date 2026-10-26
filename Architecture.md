# Architecture

## Layer Diagram

Three layers — **steps → services → client** — with models, context and helpers beside them. Steps never build paths or touch the transport; services never assert; the client is the only place an HTTP request is made.

```mermaid
flowchart TD
    F["Feature files (Gherkin)<br/>features/play_qa_api/*.feature"] -->|pytest-bdd scenarios()| S
    S["Step definitions<br/>tests/steps/*_steps.py + support.py"] <-->|save / str / render / defer| C["ScenarioContext<br/>context.py"]
    S -->|request models / factories| SV["Services<br/>services/&lt;domain&gt;.py"]
    S -->|typed assertions| A["assertions.py · json_path · domain assert_*"]
    SV -->|paths.py + Body| CL["client.request() / stream()<br/>api/client.py"]
    CL -->|throttle| P["pacing.py"]
    CL -->|contract_for| R["models/responses/ registry"]
    CL --> API[("play-qa.com /api/v1")]
    SV -->|websockets| API
```

## Layer Descriptions

### Feature Files
Plain-English Gherkin scenarios — the executable specification (45 files, 799 scenarios). Feature-level tags (`@allure.label.epic/suite/subSuite`) are inherited by every scenario and drive the Allure tree and `--epic` selection.

### Step Definitions
13 modules under `tests/steps/`, registered as pytest plugins in `conftest.py`, plus `support.py`. Each step function receives the `ctx` fixture plus the parsed arguments, resolves context keys, picks a body and calls **a service** — never the client directly:

```python
@when(quoted('Upload sample "{name}" with token "{token_key}" and save response as "{var}"'))
def upload_with_token(ctx, name, token_key, var):
    _upload(ctx, var, bearer(ctx, token_key), file=sample(name))
```

**Keyword typing.** pytest-bdd matches a step by text *and* keyword (`And`/`But` inherit the previous keyword). Assertions are `@then`, HTTP actions `@when`/`@given`, and steps the features use after Given *and* When/Then (`Extract`, `Generate …`, `Save …`, `a user with token …`, `Get and check status code`) use the keyword-agnostic `@step`.

### Step Support Helpers (`tests/steps/support.py`)

| Helper | What it does |
|---|---|
| `quoted(template)` | Step parser for phrases whose arguments are all quoted strings. Every `"{name}"` compiles to `(?P<name>[^"]*)` — a quote-free match, empty allowed |
| `bearer(ctx, token_key)` | `Authorization: Bearer <ctx.str(token_key)>` via `api.auth.bearer` |
| `raw_header(ctx, value)` | A verbatim `Authorization` value; `${key}` placeholders are rendered (`bearer ${token}`) |
| `save_created(ctx, var, create, cleanup)` | Create a resource, register its deletion from the 201 body, save the response — also when the 201 body breaks its contract |
| `route_call(routes, name)` | Auth-matrix outlines address protected routes by name — one call per route with any credentials (via `utils.lookup.choose`, which lists valid names on a typo) |

**Why `quoted()`.** `parsers.parse('… for "{id}" and save response as "{var}"')` compiles `{id}` to a lazy `.+?` that can swallow quotes, so it *also* matches `… for "x" with raw auth header "Bearer" and save response as "r"` (id = `x" with raw auth header "Bearer`). Two definitions then match one step and pytest-bdd silently picks one. `quoted()` keeps the same readable template but makes sibling phrasings unable to overlap, and also accepts an empty string (`parse` needs ≥ 1 char). It is **not** used for `… with raw body "{…}"` steps: their JSON carries escaped quotes (`{\"role\":…}`), so those keep `parsers.parse` + `utils.gherkin.raw_json()`. `tools/check_steps.py` reports any remaining ambiguity.

**Why `save_created()`.** `client.request()` raises `ContractViolation` *after* the resource exists on the server. A leaked upload or webhook inbox counts against a per-IP quota (20 active inboxes per IP), so the helper catches the violation, registers the cleanup from `violation.response` and re-raises. It binds the response to a local first — Python unbinds the `except … as` name when the block ends, so a deferred lambda would otherwise fail with `NameError` at cleanup time.

### Services (`src/play_api/services/<domain>.py`)
One module per API domain: `users`, `admin`, `login` (`/login`, `/auth/basic`, `/store/login`), `jwt`, `mail`, `files`, `webhooks`, `bug_reports`, `buggy`, `chaos`, `challenges`, `system`, `docs`, `realtime`. A service takes plain values (never `ctx`), calls the client with a path from `api/paths.py` and a request model, and returns the `httpx.Response` untouched — assertions stay in steps and contracts.

```python
def create(body: JsonBody) -> httpx.Response:
    return client.post(paths.USERS_CREATE, body)
```

`JsonBody` is a request model or any raw JSON value (for the deliberately broken `… with raw body` payloads).
`realtime.py` is the one service with its own transport: `sse_progress()` reads a Server-Sent Events stream through `client.stream()`, and `ws_connect()` opens `/ws/echo` with the `websockets` sync client (httpx cannot speak WebSocket; the base URL is rewritten `https` → `wss`). `WsSession.receive_json()` / `echo()` make every frame its own Allure step.

### HTTP Client (`src/play_api/api/client.py`)
One module-level `httpx.Client(base_url=settings.base_url, timeout=settings.request_timeout)`. `request(method, path, *, json, content, files, params, headers, follow_redirects, timeout)` is the single choke point:

- **Allure sub-step per call** — `allure.step(f"{method} {path}")`, nested inside the Gherkin step, with `Query Params`, `Request Headers`, `Request Body` / `Multipart Files`, `Status`, `Response Headers` and `Response Body` attachments (allure-python has no per-step parameters, so small attachments carry that data). Bodies over 64 KiB are truncated in the attachment; binary bodies are summarised as `<N bytes, content-type>`. Followed redirects are attached as `Redirect` hops.
- **Bodies** — `json=` takes a request model (`Body` → `to_body()`), any JSON value, or **`RawJson`**: a `str` subclass sent *verbatim* as `application/json`, for malformed payloads (truncated JSON) no Python value can represent. `content=` sends raw text/bytes; `files=` sends multipart parts (form fields as `(None, value, None)`).
- **Header trimming** — header values are trimmed before sending. h11 (httpx's HTTP/1.1 layer) refuses `"Bearer "` with `LocalProtocolError: Illegal header value`; axios trims the same way, so `"Bearer "` reaches the server as `"Bearer"` → `INVALID_TOKEN_FORMAT`. The attachment shows the value as the step wrote it. Headers may also be a list of pairs when a header repeats.
- **Pacing** — `pacing.throttle(method, path)` runs before every request: if the previous call to the same server-side bucket was less than one refill interval ago, it sleeps the remainder. See [Rate Limiting & Pacing](Rate-Limiting-and-Pacing).
- **Contract check** — every 2xx response with a JSON body is validated against `contract_for(method, path)` inside a nested `Contract: <Name>` sub-step. A violation raises **`ContractViolation`** (an `AssertionError` that still carries `.response`, so a create step can register its cleanup). 204/304 and HEAD have no body and are not checked.
- **Timeouts** — a per-call `timeout` overrides the client default. An `httpx.TimeoutException` is recorded as a `Timeout` attachment inside the sub-step (which stays green — in the chaos scenarios a timeout *is* the expected outcome) and re-raised after it. `timing.timed(call)` turns it into an `Outcome(result, seconds)` so steps can assert on the timeout and the wall time.
- **Redirects** are not followed unless `follow_redirects=True`.
- **`stream()`** — a context manager for SSE and raw byte streams: same sub-step (`… (stream)`), request attachments and pacing, but the body is not read up front.

`api/auth.py` builds the `Authorization` header variants: `bearer(token)` (adds the prefix once, raises on `None`), `raw(value)`, `none()` and `basic("user:pass")`. See [Authorization Header Testing](Authorization-Header-Testing).

### Request Models and Factories
`models/requests.py` — pydantic models with `extra="forbid"` deriving from `Body`:

```python
def to_body(self) -> dict[str, Any]:
    return self.model_dump(by_alias=True, exclude_none=True)
```

`exclude_none` means unset optional fields are not sent at all (no `null`s). There is a model for every request body (`CreateUserReq`, `CreateAdminReq`, `SetRoleReq`, `LoginReq`, `JwtLoginReq`, `StoreLoginReq`, `JwtRefreshReq`, `JwtDecodeReq`, `RevealHintReq`, `CartReq`, `CreateMailboxReq`, `SendToReq`, `SendMessageReq`, …).

`models/factories.py` builds ready-made bodies so steps stay one-liners: `minimal_user(country=None)`, `admin(seed_code=…)`, `user_from_context(ctx)` (assembled from keys earlier steps saved), `random_update()`, `random_patch()`, `user_with_all_optional_fields()`, `perfect_bug_report()` and named `bug_report(variant)`s, `cart(spec)`. See [Models Reference](Models-Reference).

### Response Contracts (`models/responses/`)
One module per domain, each with pydantic contracts and a `CONTRACTS_2XX` tuple of `(method, path regex, contract)` rows; `responses/__init__.py` concatenates them (64 rows, 51 contract classes) and exposes `contract_for(method, path)` — the registry the client uses. Rules:

- **Strict** — `Contract` sets `strict=True`: an `int` field rejects `"900"`, a `bool` rejects `"true"` / `1`.
- `extra="allow"` — the API may add fields; contracts list only documented, always-present ones (optional → `| None = None`; always present but nullable → `Field(...)`).
- `Contract.check(body)` turns a `ValidationError` into a readable `AssertionError` with the body.
- `base.py` holds the shared `ErrorEnvelope` and `assert_error_code(body, code)` / `assert_has_request_id(body)`; domain modules add their own `assert_*` helpers.

### Generic Assertions (`src/play_api/assertions.py`)
Reusable typed checks so steps stay one-liners and failure messages are informative: `assert_sorted`, `assert_every_item`, `assert_every_item_equals`, `assert_total_pages`, `link(response, rel)` (Link header), `assert_plain_text`, `assert_cloudflare_page`, `assert_plan_replays` (flaky retry plans), `assert_sse_progress` / `assert_sse_done`, `assert_jwt_claim` / `assert_jwt_lifetime`, and `as_text()` (JS `String()` parity: booleans lowercase). Paths are dotted (`get_path`), never substring matches on a serialised body.

### Utilities (`src/play_api/utils/`)
- `json_path.get_path(obj, "metadata.role")` → value or `None` (array indexes work: `"messages.0.subject"`); `has_path` is `True` only if every segment is a real key / index
- `gherkin.raw_json()` (unescapes `\"` before `json.loads`; invalid JSON on purpose comes back as `RawJson`), `unescape_quotes()` (Examples cells deliver `\"` with a doubled backslash), `query_pairs()` (`"limit=3&filter=a:1&filter=b:2&sort="` keeps repeats and empty values)
- `generator` (random data in the API's exact shapes), `jwt_tools.craft(kind, genuine)` (forged / malformed JWTs), `samples.sample(name)` (in-memory upload files), `webhook_sign` (`X-PlayQA-Signature`), `lookup.choose`

### Scenario Context (`src/play_api/context.py`)
A function-scoped fixture over a session-scoped global dict. Beyond `save` / `get` / `opt` / `response` / `body`:

| Method | Behaviour |
|---|---|
| `str(key)` | The value as text; an unknown key is a literal, with its `${key}` placeholders interpolated |
| `render(template)` | Interpolates `${key}` placeholders (queries, raw bodies, raw headers); an unknown key fails loudly |
| `require(key)` | The stored value, or a `KeyError` when a previous step did not save it |
| `defer(action)` | Registers a teardown action; the `ctx` fixture runs them LIFO after the scenario, pass or fail, and reports errors as warnings |

See [Scenario Context](Scenario-Context).

### Shared JWT Session (`src/play_api/jwt_session.py`)
`/jwt/login` is rate-limited and every call counts (400s too), so scenarios that only *need* a token pair use `Given a shared JWT session`. `shared_jwt_session(global_store)` creates one user, logs in twice (a normal pair and an access token with a 1-second TTL), sleeps 2 s so the short token is expired, and caches a frozen `JwtSession` (user id, email, opaque token, access, refresh, expired access) in the `_g` store. It is rebuilt after 10 minutes — well inside the 900 s access-token lifetime; the refresh token is reusable.

### Config
`src/play_api/config.py` — `pydantic-settings` reads `.env` and the process environment (environment wins): `base_url`, `request_timeout` (seconds), `admin_seed_code`. See [Configuration Reference](Configuration-Reference).

## Data Flow — Example: Upload a File with a Token

```
Feature: Given a user with token "token"
  → accounts_steps.a_user: users.create(factories.minimal_user())
      → client.post(paths.USERS_CREATE, body) → request("POST", …)
         pacing.throttle (create-user bucket) · Contract: UserResponse
  → assert 201, ctx.save("token", body["access_token"])

Feature: When Upload sample "tiny.png" with token "token" and save response as "response"
  → files_steps.upload_with_token: bearer(ctx, "token"), samples.sample("tiny.png")
  → support.save_created(ctx, "response", create, cleanup)
      create  = files.upload(headers, file=…) → client.post(paths.FILES_UPLOAD, files=[…])
         → with allure.step("POST /api/v1/files/upload"):
              attach Request Headers / Multipart Files
              pacing.throttle (file-upload bucket)
              _client.request(…)
              attach Status / Response Headers / Response Body
              with allure.step("Contract: FileUploadResponse"): FileUploadResponse.check(body)
      201 → ctx.defer(lambda: files.delete(body["file_id"], headers))
      ctx.save("response", response)

Feature: Then Get and check status code 201 from "response"
     And Assert field "content_type" equals "image/png" in response "response"
  → common_steps: get_path(ctx.body("response"), "content_type")

After the scenario (pass or fail): ctx fixture → run_cleanups() → DELETE /api/v1/files/{file_id}
```
