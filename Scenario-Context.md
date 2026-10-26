# Scenario Context

`src/play_api/context.py` defines `ScenarioContext`, the variable store that lets Gherkin steps share data — responses, ids, tokens, generated values — through string keys. Every step receives it as the `ctx` fixture (`tests/conftest.py`).

## API

```python
ctx.save(key, value)                  # store (local, or global with the _g suffix)
ctx.get(key, fail_if_missing=False)   # value; unknown key → the key itself (passthrough), or KeyError if fail_if_missing
ctx.require(key)                      # get(key, fail_if_missing=True) — "a previous step must have saved this"
ctx.opt(key)                          # value or None — for optional body parts
ctx.str(key)                          # get() as text; a literal containing ${…} is interpolated
ctx.render(template)                  # replace every ${key} with its value; an unknown key fails loudly
ctx.response(var)                     # the saved httpx.Response (fails if missing or not a response)
ctx.body(var)                         # parsed JSON of that response; None if empty; raw text if not JSON
ctx.defer(action)                     # register a cleanup callable, run after the scenario
ctx.run_cleanups()                    # run them (LIFO) and return the errors — called by the fixture
```

Which one a step uses:

| Need | Method |
|---|---|
| A step argument that is a key **or** a literal (`"userId"`, `"notanobjectid"`) | `ctx.str` |
| A raw body / query / header with `${key}` placeholders | `ctx.render` |
| A value that must exist (the open WebSocket, a timed outcome, SSE events) | `ctx.require` |
| An optional input that should be absent from the body when unset | `ctx.opt` |
| The response saved by an earlier HTTP step | `ctx.response` / `ctx.body` |

## Fixtures

```python
@pytest.fixture(scope="session")
def global_ctx() -> dict[str, Any]:              # the `_g` store — lives for the whole run
    return {}

@pytest.fixture
def ctx(global_ctx) -> Iterator[ScenarioContext]:
    context = ScenarioContext(global_ctx)        # fresh local store per scenario, over the global one
    yield context
    for error in context.run_cleanups():
        warnings.warn(f"scenario cleanup failed: {error!r}", stacklevel=1)
```

Because the instance is function-scoped, each scenario gets a fresh local store automatically; nothing has to register "the current scenario". The run is single-threaded (one global store) — do not add pytest-xdist.

## Variable scoping

| Key | Stored in | Looked up in |
|---|---|---|
| `email` (no suffix) | local (this scenario) | local, then global |
| `email_l` | local, as `email` | local, then global |
| `email_g` | global, as `email` | global only |

The suffix is stripped before storing: after `save("email_g", …)` in one scenario, a later scenario's plain `"email"` finds the global value (unless it saved a local `email` first). Global state persists for the entire run — use `_g` only for intentional cross-scenario dependencies. No feature file uses `_g` / `_l` keys today; the run-wide state that does exist (the JWT session below) is kept in the global dict by code, not by Gherkin keys.

## Passthrough and the collision rule

If `ctx.get(key)` finds nothing in either store it returns the key **itself**. This lets Gherkin pass literal values without a prior `Save string` step:

```gherkin
When Send HEAD exists request for "notanobjectid" and save response as "response"
# ctx.str("notanobjectid") → "notanobjectid"
And Assert field "claims.type" equals "access" in response "response"
# "access" was never saved → compared as the literal
```

Consequence: **never save a context key that collides with a literal used in assertions.** `Set bio of length 501` stores the bio under `profileBio`, so `Assert field "error.details" contains "bio"` still compares against the literal `"bio"`. The flip side: a typo in a key name silently becomes a literal — use `ctx.require` / `ctx.render` where a missing key must fail.

## `${key}` interpolation

`ctx.render("filter=address.country:${country}")` substitutes saved values and raises `KeyError` for an unknown key. `ctx.str(x)` calls `render` only when `x` is *not* a saved key and contains `${` — so expected values such as `"/api/v1/webhooks/in/${ingestToken}"` and Examples cells such as `${token}` work in steps that resolve through `ctx.str`. See [Step Definitions Reference](Step-Definitions-Reference#argument-conventions) for which steps render their raw bodies, queries and headers.

## `body()` and non-JSON responses

`ctx.body(var)` returns the parsed JSON, `None` for an empty body (204 / HEAD), and the **raw text** for non-JSON content — e.g. a Cloudflare 521 HTML page. Assertions then fail with a readable `Field 'id' not found in response. Body: <!DOCTYPE html>…` instead of a `JSONDecodeError` traceback (which Allure would classify as *broken*). Steps that need bytes (file downloads, cart totals parsed with `Decimal`) read `ctx.response(var).content` / `.text` directly.

## Cleanups — `defer()` / `run_cleanups()`

Anything a scenario creates server-side and does not delete itself must be deleted afterwards: webhook inboxes are capped at 20 active per IP, uploaded files share a storage budget.

- `ctx.defer(fn)` appends a callable; after the scenario — **pass or fail** — the `ctx` fixture runs them in LIFO order.
- `run_cleanups()` catches every exception and returns the list, so one failing cleanup does not skip the rest; the fixture reports each as a `warnings.warn(...)` (visible in pytest's warnings summary) instead of failing the scenario.
- `tests/steps/support.save_created(ctx, var, create, cleanup)` is the helper for create steps: on a 201 it defers `cleanup(body)`, even when the 201 body violated its contract (`ContractViolation` still carries the response). Used by the file-upload and webhook-inbox steps.
- `Open the WebSocket echo …` defers `session.close`.

## Shared JWT session

`/jwt/login` allows 5 calls per minute and every call counts, so scenarios that only *need* a token pair (me / refresh / decode) share one. `src/play_api/jwt_session.py`:

```python
def shared_jwt_session(global_store: dict[str, Any]) -> JwtSession: ...
```

- Kept in the global store (the `global_ctx` dict) under `"jwt_session"`; built on first use and **rebuilt after 600 s** (well inside the 900 s access-token lifetime).
- Building it creates a minimal user, does one normal JWT login and one with `access_ttl_seconds=1`, then sleeps 2 s so that second access token is expired for the rest of the run — all `TOKEN_EXPIRED` cases share it.
- The step `Given a shared JWT session` (`auth_steps.py`) copies it into the scenario's local store:

| Key | Value |
|---|---|
| `jwtUserId` | id of the session's user |
| `jwtEmail` | its email |
| `jwtOpaqueToken` | the opaque `access_token` from `/users/create` |
| `jwtAccess` | JWT access token |
| `jwtRefresh` | JWT refresh token (reusable) |
| `jwtExpiredAccess` | access token minted with a 1-second TTL — already expired |

## Keys that steps save implicitly

Besides the `"{var}"` / `"{key}"` names you pass, some steps write fixed keys:

| Key(s) | Saved by |
|---|---|
| `generatedEmail`, `generatedPassword` | every user/admin create step in `accounts_steps.py` (for a later `Login with "generatedEmail" and "generatedPassword" …`) |
| `_setup` | the composite `a user with … token …` / `an admin with …` steps (the create response) |
| `sentBody` | `Send POST to webhook ingest … with JSON body …`, `Post chaos echo as … with body …` |
| `<var>Seconds` | chaos delay / timeout steps — wall time of the call; `<var>` holds the response **or** the `httpx.TimeoutException` |
| `websocket` | `Open the WebSocket echo …` — the open session used by the `Send the text/bytes … over the WebSocket` steps |
| `sandboxId`, `sandboxToken`, `sandboxEmail`, `sandboxPassword` | `Extract the sandbox from "{var}"` (challenges) |
| `jwtUserId` … `jwtExpiredAccess` | `a shared JWT session` |
| `profileBio`, `employment`, `settings`, `interests` | `Set bio of length …`, `Set employment status …`, `Set theme …`, `Set interests …` |

Avoid using these names for your own values.

## Example

```gherkin
Scenario Outline: Get user with malformed Authorization "<label>" returns 401 INVALID_TOKEN_FORMAT
  Given a user with id "userId" and token "token"
  When Send GET user request for "userId" with raw auth header "<header>" and save response as "response"
  Then Get and check status code 401 from "response"
  And Assert error code is "INVALID_TOKEN_FORMAT" in response "response"
  Examples:
    | label       | header    |
    | bare Bearer | Bearer    |
    | no prefix   | ${token}  |
```

`a user with id … and token …` saves `userId` and `token`; `"userId"` is then resolved by `ctx.str`, and the `${token}` cell is interpolated by `ctx.render` inside the raw-auth-header step, so the second row sends the bare token without a `Bearer` prefix.
