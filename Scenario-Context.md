# Scenario Context

`src/play_api/context.py` defines `ScenarioContext`, the variable store that lets Gherkin steps share data within and across scenarios. Every step receives it as the `ctx` fixture (`tests/conftest.py`).

## API

```python
ctx.save(key, value)                  # store a value (local, or global with the _g suffix)
ctx.get(key, fail_if_missing=False)   # retrieve; unknown key → the key itself (passthrough) or KeyError
ctx.opt(key)                          # retrieve or None — for optional fields
ctx.str(key)                          # get() + str()
ctx.response(var_name)                # the saved httpx.Response (KeyError if missing)
ctx.body(var_name)                    # parsed JSON body; None if empty; raw text if not JSON
```

## Fixtures

```python
@pytest.fixture(scope="session")
def global_ctx() -> dict:               # the `_g` store — lives for the whole run
    return {}

@pytest.fixture
def ctx(global_ctx) -> ScenarioContext: # fresh local store per scenario, layered over the global one
    return ScenarioContext(global_ctx)
```

Because the instance is function-scoped, the local store does not need to be keyed by scenario name (the JS module singleton had to, via a `Before` hook calling `setScenario`).

## Variable Scoping

### Local scope (default)
Any key without a suffix is scoped to the current scenario.

```gherkin
Given Generate email and save as "email"
```

### Explicit local (`_l` suffix)
Same as default; the suffix is stripped before storing.

### Global scope (`_g` suffix)
The suffix is stripped and the value goes into the session-scoped dict shared by **all** scenarios.

```gherkin
# Scenario 1 — create the duplicate seed
Given Generate email and save as "email_g"

# Scenario 2 — reference it
Given Save context value "email_g" as "email"
```

Lookups without a suffix check the local store first, then the global one.

> Global state persists for the entire run. Use `_g` only for intentional cross-scenario dependencies (duplicate-email negatives).

## Passthrough Behavior

If `ctx.get(key)` finds nothing in either scope it returns the key **itself**. This lets Gherkin pass literal values without a prior `Save string`:

```gherkin
When Send HEAD exists request for "notanobjectid" and save response as "response"
# ctx.str("notanobjectid") → "notanobjectid"
```

Consequence: never create a context key that collides with a literal used in assertions. `Set bio of length 501` stores the bio under `profileBio` so `Assert field "error.details" contains "bio"` still compares against the literal `"bio"`.

## `body()` and Non-JSON Responses

`ctx.body(var)` returns the parsed JSON, `None` for an empty body (204 / HEAD), and the **raw text** for non-JSON content — e.g. a Cloudflare 521 HTML page. Assertions then fail with a readable `Field 'id' not found in response. Body: <!DOCTYPE html>…` instead of a `JSONDecodeError` traceback (which Allure would classify as *broken*).

## Example — End-to-End Flow

```gherkin
Scenario: Create then patch then verify
  Given Generate email and save as "email"
  And Generate username and save as "username"
  And Generate password and save as "password"
  And Generate first name and save as "firstName"
  And Generate last name and save as "lastName"
  When Create user with body and save response as "createRes"
  Then Get and check status code 201 from "createRes"
  And Extract "id" from "createRes" and save as "userId"
  And Extract "access_token" from "createRes" and save as "token"
  Given Generate email and save as "email"
  When Patch user "userId" with field "email" value "email" token "token" and save response as "patchRes"
  Then Get and check status code 200 from "patchRes"
```
