# Step Definitions Reference

All steps are available in every feature file. Below, `"{x}"` is a double-quoted string argument (Cucumber `{string}`) and `{n}` an unquoted integer (`{int}`, declared as `{n:d}` in `parsers.parse`). The Gherkin phrasing is identical to play-api-js.

**Context resolution:** any string argument that names a variable is looked up in the [Scenario Context](Scenario-Context) first; if no such key exists the literal text is used. Pick literals that cannot collide with a context key (the bio setter stores `profileBio`, so the literal `"bio"` stays usable).

**Keyword typing:** pytest-bdd matches by keyword. Steps marked ⚙ are registered with `@step` and match after Given, When *and* Then; all `Assert …` steps are `@then`, request steps are `@when` (except `Create minimal user`, `@given`). Verify with `uv run python tools/check_steps.py`.

---

## common_steps.py

### Data Generation ⚙

| Step | Description |
|---|---|
| `Save string "{value}" as "{key}"` | Store a literal string value in context |
| `Save context value "{src}" as "{dest}"` | Copy one context value to another key (e.g. global `email_g` → local `email`) |
| `Generate email and save as "{key}"` | Random `xxxxxxxxxx@play-qa.com` |
| `Generate username and save as "{key}"` | Random `user_xxxxxxxx` |
| `Generate password and save as "{key}"` | Random `Pass_xxxxxxxxxx!1` |
| `Generate first name and save as "{key}"` | Random `Testxxxxxx` |
| `Generate last name and save as "{key}"` | Random `Userxxxxxx` |
| `Generate sender email and save as "{key}"` | Random `xxxxxxxx@example.com` |
| `Generate message subject and save as "{key}"` | Random `Subject xxxxxx` |
| `Generate message body and save as "{key}"` | Random `Body xxxxxxxxxx` |
| `Generate invalid email and save as "{key}"` | `notanemail_xxxx` (no `@`) |
| `Generate short password and save as "{key}"` | 4-char string (below the 8 minimum) |
| `Generate fake mongo id and save as "{key}"` | 24 random digits (not a real ObjectID) |
| `Generate fake uuid and save as "{key}"` | `00000000-0000-0000-0000-xxxxxxxxxxxx` |
| `Generate phone number and save as "{key}"` | `+1xxxxxxxxxx` |
| `Generate string of length {n} and save as "{key}"` | Lower-case alphanumeric string of given length |
| `Generate local part and save as "{key}"` | 10-char lower-case alphanumeric mailbox local part |
| `Generate local part with underscore and hyphen and save as "{key}"` | `my_xxxxxx-box` — exercises the allowed `_` and `-` |
| `Get current date and save as "{key}"` | Today's date as `YYYY-MM-DD` |

### Extract ⚙

| Step | Description |
|---|---|
| `Extract "{field}" from "{var}" and save as "{key}"` | Copy a dotted-path field from a saved response into context (e.g. `"metadata.role"`), stored as `str`; fails if null/missing |

### Status Code

| Step | Description |
|---|---|
| `Get and check status code {n} from "{var}"` ⚙ | Assert HTTP status code on a saved response |
| `Assert response is not a server error in "{var}"` | Status < 500 |
| `Assert status code is one of "{codes}" in "{var}"` | Status is in a comma-separated list, e.g. `"200,400"` |

### Header Assertions (httpx headers are case-insensitive)

| Step | Description |
|---|---|
| `Assert response header "{h}" equals "{expected}" in "{var}"` | Exact header value match (expected resolved from context) |
| `Assert response header "{h}" contains "{expected}" in "{var}"` | Header value substring match |
| `Assert response header "{h}" is present in "{var}"` | Header exists with a non-empty value |

### Typed Body-Field Assertions (dotted paths, own-key semantics)

| Step | Description |
|---|---|
| `Assert field "{f}" equals "{expected}" in response "{var}"` | `str(value)` equals expected (resolved from context); booleans render as `true`/`false` like JS; array indexes work (`"messages.0.subject"`) |
| `Assert field "{f}" is not null in response "{var}"` | Field exists and is not `null` |
| `Assert field "{f}" contains "{expected}" in response "{var}"` | String field contains substring (e.g. `"error.details"` contains `"bio"`) |
| `Assert field "{f}" is present in response "{var}"` | Every path segment is a real key (value may be null/empty) |
| `Assert field "{f}" is absent in response "{var}"` | Path is **not** present — use for `password`, `access_token`, `body` |
| `Assert response body is empty in "{var}"` | Response has no content (204 responses) |
| `Assert response has request_id in "{var}"` | Non-empty `request_id` in the error envelope (`ErrorEnvelope` contract) |

### Context Value Assertions

| Step | Description |
|---|---|
| `Assert "{key}" not null` | Context value is truthy |
| `Assert "{key}" equals "{expected}"` | Context value equals expected (both resolved from context) |
| `Assert "{key}" contains "{expected}"` | Context value contains substring |
| `Assert "{key}" matches regex "{regex}"` | `re.search(regex, value)` |

### Debug

| Step | Description |
|---|---|
| `Print response "{var}"` | Print response status + body (visible with `pytest -s`) |

---

## accounts_steps.py

### Create User

| Step | Description |
|---|---|
| `Create minimal user and save response as "{var}"` (Given) | Random minimal user; also saves `generatedEmail` and `generatedPassword` |
| `Create user with body and save response as "{var}"` | Uses `email`, `username`, `password`, `firstName`, `lastName` from context |
| `Create user with full body and save response as "{var}"` | As above plus optional context values: `gender`, `profileBio`, `dateOfBirth`, `interests`, `avatarUrl`, `contacts`, `address`, `employment`, `settings` |
| `Create user with all optional fields and save response as "{var}"` | Random user with every optional pydantic sub-model populated |
| `Create user with raw body "{json}" and save response as "{var}"` | POST with literal JSON (via `raw_json`) — for invalid/edge-case bodies |

### Optional-field inputs (consumed by "Create user with full body")

| Step | Description |
|---|---|
| `Set employment status "{status}"` | Saves `employment = {"status": …}` |
| `Set theme "{theme}"` | Saves `settings = {"theme": …}` |
| `Set interests "{csv}"` | Comma-separated list → list; `""` → empty list (registered with `parsers.re` because `parse`'s `{}` needs ≥ 1 char) |
| `Set bio of length {n}` | Saves a random string (with spaces) of that length as `profileBio` |
| `Generate username of length {n} and save as "{key}"` | Alphanumeric username of exact length (boundary tests 3 / 30 / 31) |

### Get / List / Exists

| Step | Description |
|---|---|
| `Send GET user request for "{id}" and save response as "{var}"` | GET `/users/get/:id` |
| `Send GET users list request and save response as "{var}"` | GET `/users/list` with defaults |
| `Send GET users list request with page "{page}" per_page "{per_page}" and save response as "{var}"` | GET `/users/list?page=…&per_page=…` — string-typed so boundary rows can pass `abc`, `-5`, `xyz` |
| `Send HEAD exists request for "{id}" and save response as "{var}"` | HEAD `/users/exists/:id` |
| `Send GET exists request for "{id}" and save response as "{var}"` | GET `/users/exists/:id` (CDN alias) |

### Update (PUT)

| Step | Authorization |
|---|---|
| `Update user "{id}" with token "{token}" and save response as "{var}"` | `Bearer <token>`; body from context (`email`, `username`, `firstName`, `lastName`) |
| `Update user "{id}" with raw body "{json}" token "{token}" and save response as "{var}"` | `Bearer <token>`; literal JSON body |
| `Update user "{id}" with raw auth header "{header}" and save response as "{var}"` | header value sent **as written** (trimmed of surrounding whitespace — see below); random valid body |
| `Update user "{id}" with no auth token and save response as "{var}"` | **no** `Authorization` header; random valid body |

### Patch (PATCH)

| Step | Authorization |
|---|---|
| `Patch user "{id}" with field "{field}" value "{value}" token "{token}" and save response as "{var}"` | `Bearer <token>`; `{field: value}` (value resolved from context) |
| `Patch user "{id}" with raw body "{json}" token "{token}" and save response as "{var}"` | `Bearer <token>`; literal JSON body |
| `Patch user "{id}" with empty body token "{token}" and save response as "{var}"` | `Bearer <token>`; body `{}` |
| `Patch user "{id}" with raw auth header "{header}" and save response as "{var}"` | raw header; body `{"username": <random>}` |
| `Patch user "{id}" with no auth token and save response as "{var}"` | no `Authorization` header |

### Delete

| Step | Authorization |
|---|---|
| `Delete user "{id}" with token "{token}" and save response as "{var}"` | `Bearer <token>` |
| `Delete user "{id}" with raw auth header "{header}" and save response as "{var}"` | raw header |
| `Delete user "{id}" with no auth token and save response as "{var}"` | no `Authorization` header |

### Login / Logout

| Step | Description |
|---|---|
| `Login with "{email}" and "{password}" and save response as "{var}"` | POST `/login` with email/password from context (`LoginReq`) |
| `Login with raw body "{json}" and save response as "{var}"` | POST `/login` with literal JSON |
| `Logout user "{id}" with token "{token}" and save response as "{var}"` | POST `/users/logout/:id` (no body) with `Bearer <token>` |
| `Logout user "{id}" with raw auth header "{header}" and save response as "{var}"` | raw header |
| `Logout user "{id}" with no auth token and save response as "{var}"` | no `Authorization` header |

See [Authorization Header Testing](Authorization-Header-Testing) for which `error.code` each variant produces.

### Typed Assertions

| Step | Description |
|---|---|
| `Assert error code is "{code}" in response "{var}"` | `ErrorEnvelope` contract, `error.code` equals expected (all endpoints with the standard envelope, including mail) |
| `Assert user response has all core fields in "{var}"` | `UserResponse` contract: `id`, `email`, `username`, `profile`, `metadata` |
| `Assert login response is successful in "{var}"` | `LoginResponse` contract and `success == true` |
| `Assert users list is not empty in "{var}"` | `UsersListResponse` contract, `users` non-empty |
| `Assert users list items have no "{field}" field in "{var}"` | No item in `users[]` exposes the field (e.g. `access_token`, `password`) |

---

## health_steps.py

| Step | Description |
|---|---|
| `Send GET health request and save as "{var}"` | GET `/health` |
| `Send GET health request with X-Request-ID "{id}" and save as "{var}"` | GET `/health` with a custom `X-Request-ID` (resolved from context) — the server echoes it |

---

## basic_auth_steps.py

`GET /auth/basic` uses a **non-standard** error shape `{ error, message }` — assert with `Assert field "message" equals …`, not `Assert error code`.

| Step | Description |
|---|---|
| `Send GET basic auth request with no auth header and save as "{var}"` | No `Authorization` header |
| `Send GET basic auth request with credentials "{user:pass}" and save as "{var}"` | → `Authorization: Basic <base64>` |
| `Send GET basic auth request with raw auth header "{header}" and save as "{var}"` | Header value as written (wrong scheme, bad base64, …) |

---

## mail_steps.py

### Create Mailbox

| Step | Description |
|---|---|
| `Create mailbox and save response as "{var}"` | POST `/mail/create` with `{}` |
| `Create mailbox with domain "{domain}" and save response as "{var}"` | POST with a specific domain |
| `Create mailbox with local_part "{lp}" and save response as "{var}"` | POST with a literal local part |
| `Create mailbox with context local_part "{key}" and save response as "{var}"` | POST with a local part taken from context |
| `Create mailbox with domain "{domain}" local_part "{lp}" and save response as "{var}"` | POST with both fields |
| `Create mailbox with raw body "{json}" and save response as "{var}"` | POST with literal JSON |

### Get / Delete Mailbox

| Step | Description |
|---|---|
| `Get mailbox with token "{token}" and save response as "{var}"` | GET `/mail/:token` |
| `Delete mailbox with token "{token}" and save response as "{var}"` | DELETE `/mail/:token` |

### Messages

| Step | Description |
|---|---|
| `Get messages for token "{token}" and save response as "{var}"` | GET `/mail/:token/messages` |
| `Get message "{id}" for token "{token}" and save response as "{var}"` | GET `/mail/:token/messages/:id` |
| `Send message to token "{token}" from "{from}" subject "{subject}" body "{body}" and save response as "{var}"` | POST `/mail/:token/send` using context values (`SendMessageReq`) |
| `Send message to token "{token}" with raw body "{json}" and save response as "{var}"` | POST with literal JSON |

### Assertions

| Step | Description |
|---|---|
| `Assert messages list "{var}" items have no full body` | `MessagesListResponse` contract: every item has `body_preview` and **no** `body` / `html_body` / `headers` |

Mailbox field checks use the generic steps: `Assert field "token" is not null …`, `Assert field "count" is present …`, `Assert error code is "MAILBOX_NOT_FOUND" in response …`.

---

## options_steps.py

| Step | Description |
|---|---|
| `Send OPTIONS users request and save response as "{var}"` | OPTIONS `/users/options` (returns 204, empty body, via Cloudflare) |

The JS project also defines three OPTIONS-specific assertions that no feature uses; the Python port omits them (no dead steps).

---

## Adding a new step

1. Write the Gherkin first — the phrasing must be shared with the JS/Java projects.
2. Put the definition in the matching module with `parsers.parse('… "{name}" …')`; use `{n:d}` for integers, `parsers.re` only when an argument may be empty, `@step` only when the features use the text after more than one keyword.
3. Keep the step thin — HTTP via `play_api.api.client`, paths via `play_api.api.paths`, bodies via `models/requests.py`, checks via `models/responses.py` or `json_path`.
4. `uv run python tools/check_steps.py` must print `OK`.
