# Step Definitions Reference

Every step phrase the framework registers — **259 step definitions in 13 modules** (`tests/steps/*_steps.py`, all listed in `pytest_plugins` in `tests/conftest.py`, so every step is available in every feature file). The tables below were extracted from the live pytest-bdd registry (each step function's `_pytest_bdd_step_context`, the same source `tools/check_steps.py` reads), so the phrases are exact. `uv run python tools/check_steps.py` prints the current count.

**How to read the tables**

- **Step** — the phrase as written in Gherkin. `"{x}"` is a quoted string argument; `{n:d}` is an unquoted integer. For `re` patterns the named groups are shown as `{x}`.
- **Keyword** — pytest-bdd matches by text *and* keyword (`And`/`But` inherit the previous one). `Given` / `When` / `Then` = only after that keyword; **any** = registered with `@step`, matches after every keyword (data setup and extraction used in all three positions).
- **Parser** — `parse` = `parsers.parse`; `quoted` = `tests/steps/support.quoted()` (see below); `re` = `parsers.re`; `exact` = plain string.
- Arguments named `…_key` / `id_key` / `token_key` are **context keys** (or literals — see passthrough); `var` names the saved response.

Modules: [common](#common_stepspy-50) · [accounts](#accounts_stepspy-51) · [admin](#admin_stepspy-9) · [auth](#auth_stepspy-21) · [mail](#mail_stepspy-14) · [files](#files_stepspy-19) · [webhooks](#webhooks_stepspy-14) · [bug_reports](#bug_reports_stepspy-13) · [buggy](#buggy_stepspy-9) · [chaos](#chaos_stepspy-30) · [challenges](#challenges_stepspy-12) · [system](#system_stepspy-7) · [realtime](#realtime_stepspy-10)

---

## Argument conventions

### Context-key passthrough

Steps resolve most string arguments through the [Scenario Context](Scenario-Context) (`ctx.str(key)`): if a key of that name was saved, its value is used; otherwise the **literal text itself** is used. So `Send GET user request for "userId" …` uses the saved id, while `Send HEAD exists request for "notanobjectid" …` sends the literal. The meaning column says "resolved from context" for expected values that go through this lookup. Pick literals that cannot collide with a saved key — that is why `Set bio of length 501` stores `profileBio`, not `bio`.

Not every argument is resolved: route names, sample names, header names, HTTP methods, `domain`, the `Assert response header … contains` substring and similar selectors are taken literally (check the step function when in doubt).

### `${key}` interpolation

Raw bodies, query strings and raw auth headers may embed context values with `${key}` — `ctx.render(text)` replaces each placeholder and **fails loudly** if the key was never saved:

```gherkin
When Create user with raw body "{\"email\":\"${email}\",\"username\":\"${username}\",…}" and save response as "response"
When Send GET users list request with query "filter=address.country:${country}&filter=settings.theme:dark" and save response as "response"
```

`ctx.str()` also interpolates when its argument is not a key but contains `${` — so an expected value such as `"/api/v1/webhooks/in/${ingestToken}"` in `Assert field … equals/contains …` works too. (Exceptions: the `chaos_steps` and `challenges_steps` query steps and the webhook repeated-header step pass their query to `query_pairs()` without `render`, so `${…}` is not interpolated there.)

### Query strings

`… with query "{query}" …` takes a raw query string, split by `utils.gherkin.query_pairs()` into ordered pairs: repeated keys (`filter=a:1&filter=b:2`) and present-but-empty values (`sort=`) survive, because the API treats `sort=` (400) differently from an absent `sort`.

### Raw bodies and quote escaping

`… with raw body "{raw}" …` steps are the only place literal JSON is allowed (deliberately broken payloads). Cucumber's `{string}` used to unescape `\"`; pytest-bdd passes the text verbatim, so `utils.gherkin.raw_json()` does it:

- in step text you write `\"` — it arrives as `\"`;
- in an **Examples** cell you also write `\"`, but the Gherkin table parser hands it over with a **doubled backslash** (`\\"`). `raw_json()` (via `unescape_quotes()`) undoes both forms;
- text that is not valid JSON (a truncated body on purpose) and the literal `null` are sent byte-for-byte as `RawJson`.

The same unescaping is applied to the webhook `with JSON body`, chaos echo `with body` and chaos cache header/ETag arguments.

### Why `quoted()` exists

`parsers.parse` compiles `"{id}"` to a lazy `.+?` that can swallow quotes, so `… for "{id}" and save response as "{var}"` would also match `… for "x" with raw auth header "Bearer" and save response as "r"` (with `id = x" with raw auth header "Bearer`). Two definitions then match one step and pytest-bdd silently picks one. `quoted(template)` (in `tests/steps/support.py`) keeps the readable template but compiles every `"{name}"` to `[^"]*` — quote-free, and empty allowed — so sibling phrasings can never overlap. Raw-body steps keep `parsers.parse`, because their JSON contains escaped quotes. The two remaining `parsers.re` steps exist because `parse`'s `{}` needs at least one character (`Set interests ""`, `Assert field … equals ""`).

### Authorization variants

Most protected-route actions come in three flavours (see [Authorization Header Testing](Authorization-Header-Testing)):

| Phrase part | Header sent |
|---|---|
| `with token "{token_key}"` | `Authorization: Bearer <value>` (`auth.bearer`; a value already starting with `Bearer ` is kept) |
| `with raw auth header "{header}"` | the value verbatim, `${key}` interpolated (`support.raw_header`) — e.g. `"bearer ${token}"` |
| `with no auth token` / `anonymously` | no `Authorization` header (`auth.none()`); "anonymously" is used where no header is a *valid* request (file upload, bug report) |

### Composite setup steps vs Create minimal user + Extract

The original (JS-ported) way to get a user is three steps:

```gherkin
Given Create minimal user and save response as "createRes"
And Extract "id" from "createRes" and save as "userId"
And Extract "access_token" from "createRes" and save as "token"
```

Scenarios that only need credentials use one composite step instead — `a user with token "{token_key}"`, `a user with id "{id_key}" and token "{token_key}"`, `an admin with token …`, `an admin with id … and token …`. They create the account, **assert 201** (a failed setup fails right there, not at a later unrelated assertion), and save only the token (and id); the response is kept under the internal key `_setup`. Use the long form when the scenario asserts on the create response itself. Both forms also save `generatedEmail` / `generatedPassword`.

---

## common_steps.py (50)

Generic steps usable with any endpoint: test data, extraction, status / header / body / context assertions.


### Data generation


| Step | Keyword | Parser | Meaning |
|---|---|---|---|
| `Save string "{value}" as "{key}"` | any | parse | Store the literal `value` under `key` |
| `Generate email and save as "{key}"` | any | parse | Random unique `<10 alnum>@play-qa.com` |
| `Generate username and save as "{key}"` | any | parse | Random unique `user_<8 alnum>` |
| `Generate password and save as "{key}"` | any | parse | Random valid `Pass_<10 alnum>!1` |
| `Generate first name and save as "{key}"` | any | parse | Faker first name, ASCII letters only (fallback `Test<6 letters>`) |
| `Generate last name and save as "{key}"` | any | parse | Faker last name, ASCII letters only (fallback `User<6 letters>`) |
| `Generate sender email and save as "{key}"` | any | parse | Faker user name + 4 alnum `@example.com` |
| `Generate message subject and save as "{key}"` | any | parse | Faker 4-word sentence + 6 alnum |
| `Generate message body and save as "{key}"` | any | parse | Faker 2-sentence paragraph + 10 alnum |
| `Generate invalid email and save as "{key}"` | any | parse | `notanemail_<4 alnum>` (no `@`) |
| `Generate fake mongo id and save as "{key}"` | any | parse | 24 random digits (well-formed length, never a real id) |
| `Generate fake uuid and save as "{key}"` | any | parse | `00000000-0000-0000-0000-<12 digits>` |
| `Generate local part and save as "{key}"` | any | parse | 10 lower-case alnum chars (mailbox `local_part`) |
| `Generate local part with underscore and hyphen and save as "{key}"` | any | parse | `my_<6 alnum>-box` — exercises the allowed `_` and `-` |
| `Generate string of length {n:d} and save as "{key}"` | any | parse | Lower-case alnum string of exactly `n` chars |
| `Generate unique country and save as "{key}"` | any | parse | `Country<12 alnum>` — isolates this scenario's users in the shared `/users/list` |
| `Save upper-cased "{src_key}" as "{dest_key}"` | any | parse | Store the upper-cased value of `src_key` under `dest_key` |

### Extract


| Step | Keyword | Parser | Meaning |
|---|---|---|---|
| `Extract header "{header}" from "{var}" and save as "{key}"` | any | parse | Copy a response header value into context; fails if the header is missing |
| `Extract "{field}" from "{var}" and save as "{key}"` | any | parse | Copy a dotted-path body field into context as text (booleans → `true`/`false`); fails if null/missing |

### Status and timing


| Step | Keyword | Parser | Meaning |
|---|---|---|---|
| `Get and check status code {code:d} from "{var}"` | any | parse | HTTP status equals `code` |
| `Assert response "{var}" took at least {seconds:d} seconds` | Then | parse | httpx `elapsed` ≥ `seconds` |

### Headers


| Step | Keyword | Parser | Meaning |
|---|---|---|---|
| `Assert response header "{header}" equals "{expected}" in "{var}"` | Then | parse | Header equals `expected` (resolved from context); header names are case-insensitive |
| `Assert response header "{header}" contains "{expected}" in "{var}"` | Then | parse | Header contains the literal `expected` substring |
| `Assert response header "{header}" is present in "{var}"` | Then | parse | Header exists and is non-empty |
| `Assert response header "{header}" is absent in "{var}"` | Then | parse | Header is not sent at all |
| `Assert header "{header}" equals field "{field}" in response "{var}"` | Then | parse | Header value equals the text of body field `field` |

### Link header (RFC 8288)


| Step | Keyword | Parser | Meaning |
|---|---|---|---|
| `Assert Link header relation "{rel}" contains "{text}" in "{var}"` | Then | parse | RFC 8288 `Link` relation `rel` exists and its URL contains `text` |
| `Assert Link header relation "{rel}" does not contain "{text}" in "{var}"` | Then | parse | `Link` relation `rel` exists and its URL does not contain `text` |
| `Assert Link header has no relation "{rel}" in "{var}"` | Then | parse | `Link` header has no relation `rel` |

### Body fields (dotted paths, own-key semantics)


| Step | Keyword | Parser | Meaning |
|---|---|---|---|
| `Assert field "{field}" equals "{expected}" in response "{var}"` | Then | re | Text of the field equals `expected` (resolved from context, `${key}` interpolated; may be empty); array indexes work (`messages.0.subject`) |
| `Assert field "{field}" is not null in response "{var}"` | Then | parse | Field exists and is not `null` |
| `Assert field "{field}" of "{var}" equals field "{other_field}" of "{other_var}"` | Then | quoted | A field of one saved response equals a field of another (and is not null) |
| `Assert field "{field}" has length {n:d} in response "{var}"` | Then | parse | `len()` of the field (string or list) equals `n` |
| `Assert field "{field}" is null in response "{var}"` | Then | parse | Field is present **and** `null` |
| `Assert field "{field}" contains "{expected}" in response "{var}"` | Then | parse | String field contains `expected` (resolved from context) |
| `Assert field "{field}" is present in response "{var}"` | Then | parse | Every path segment is a real key (the value may be null/empty) |
| `Assert field "{field}" is absent in response "{var}"` | Then | parse | Path is **not** present — e.g. `password`, `access_token` |

### Lists


| Step | Keyword | Parser | Meaning |
|---|---|---|---|
| `Assert list "{field}" has {n:d} items in response "{var}"` | Then | parse | List at `field` has exactly `n` items |
| `Assert list "{field}" has at most {n:d} items in response "{var}"` | Then | parse | List at `field` has ≤ `n` items |
| `Assert list "{field}" is sorted by "{key}" "{direction}" in response "{var}"` | Then | parse | Items of the list are ordered by `key`; `direction` is `asc`/`desc` (byte order) |
| `Assert every item of "{field}" has field "{item_field}" equals "{expected}" in response "{var}"` | Then | quoted | Every list item's `item_field` equals `expected` (resolved from context) |
| `Assert every item of "{field}" has field "{item_field}" in response "{var}"` | Then | quoted | Every list item has `item_field` |
| `Assert every item of "{field}" has no field "{item_field}" in response "{var}"` | Then | quoted | No list item has `item_field` |

### Typed (contract) checks


| Step | Keyword | Parser | Meaning |
|---|---|---|---|
| `Assert error code is "{code}" in response "{var}"` | Then | parse | `ErrorEnvelope` contract + `error.code` equals `code` |
| `Assert user response has all core fields in "{var}"` | Then | parse | Body satisfies the `UserResponse` contract |
| `Assert login response is successful in "{var}"` | Then | parse | `LoginResponse` contract + `success == true` |
| `Assert response body is empty in "{var}"` | Then | parse | Response has no content (204 / HEAD) |
| `Assert response has request_id in "{var}"` | Then | parse | `ErrorEnvelope` with a non-empty `request_id` |

### Context values


| Step | Keyword | Parser | Meaning |
|---|---|---|---|
| `Assert "{key}" equals "{expected}"` | Then | parse | Two context values (or literals) are equal as text |
| `Assert "{key}" matches regex "{regex}"` | Then | parse | Context value matches the regex (`re.search`) |

---

## accounts_steps.py (51)

`/users/*`, `/users/create-admin`, `/login`. Every create step also stores the body's credentials as `generatedEmail` / `generatedPassword` for a later `Login with …` step.


### Create user / admin


| Step | Keyword | Parser | Meaning |
|---|---|---|---|
| `Create minimal user and save response as "{var}"` | Given | parse | POST `/users/create` with a random minimal valid body (`factories.minimal_user`) |
| `a user with token "{token_key}"` | any | quoted | **Composite setup:** create a minimal user, assert 201, save its `access_token` under `token_key` |
| `a user with id "{id_key}" and token "{token_key}"` | any | quoted | Composite setup: as above, plus the user `id` under `id_key` |
| `an admin with token "{token_key}"` | any | quoted | Composite setup: POST `/users/create-admin` with the configured seed code, assert 201, save the token |
| `an admin with id "{id_key}" and token "{token_key}"` | any | quoted | Composite setup: as above, plus the admin `id` |
| `Create user in country "{country_key}" and save response as "{var}"` | any | parse | Minimal user with `address.country` = the context value (pair with `Generate unique country`) |
| `Create admin user and save response as "{var}"` | any | parse | POST `/users/create-admin` with the configured seed code; saves the response |
| `Create admin with seed code "{seed}" and save response as "{var}"` | When | quoted | Create-admin with an explicit `seed_code` (context key or literal) |
| `Create admin without seed code and save response as "{var}"` | When | parse | Create-admin body with the `seed_code` field omitted |
| `Create admin with email "{email_key}" and the published seed code and save response as "{var}"` | When | quoted | Create-admin with a given email and the configured (published) seed code |
| `Create admin with email "{email_key}" and seed code "{seed}" and save response as "{var}"` | When | quoted | Create-admin with a given email and seed code |
| `Create admin with raw body "{raw}" and save response as "{var}"` | When | parse | POST `/users/create-admin` with literal JSON (`${key}` interpolated) |
| `Create user with body and save response as "{var}"` | When | parse | POST `/users/create` from context keys (`factories.user_from_context`) |
| `Create user with full body and save response as "{var}"` | When | parse | Same as `with body` — optional parts set by `Set …` steps are included, unset ones absent |
| `Create user with all optional fields and save response as "{var}"` | When | parse | POST with every optional section filled (`factories.user_with_all_optional_fields`) |
| `Create user with raw body "{raw}" and save response as "{var}"` | When | parse | POST `/users/create` with literal JSON (`${key}` interpolated) |

### Optional-field inputs (consumed by `Create user with full body`)


| Step | Keyword | Parser | Meaning |
|---|---|---|---|
| `Set employment status "{status}"` | Given | parse | Context `employment = {status}` for the next full-body create |
| `Set theme "{theme}"` | Given | parse | Context `settings = {theme}` |
| `Set interests "{csv}"` | Given | re | Context `interests` from a comma-separated list; `""` → empty list |
| `Set bio of length {n:d}` | Given | parse | Context `profileBio` = random letters/spaces of length `n` (not `bio`, see collision rule) |
| `Generate username of length {n:d} and save as "{key}"` | Given | parse | Lower-case alnum username of exactly `n` chars |

### Get user


| Step | Keyword | Parser | Meaning |
|---|---|---|---|
| `Send GET user request for "{id_key}" and save response as "{var}"` | When | quoted | GET `/users/get/:id` without `Authorization` |
| `Send GET user request for "{id_key}" with raw auth header "{header}" and save response as "{var}"` | When | quoted | GET user with a verbatim `Authorization` value |
| `Send GET user request for "{id_key}" with token "{token_key}" and save response as "{var}"` | When | quoted | GET user with `Bearer <token>` |

### List users


| Step | Keyword | Parser | Meaning |
|---|---|---|---|
| `Send GET users list request and save response as "{var}"` | When | parse | GET `/users/list` without query |
| `Send GET users list request with page "{page}" per_page "{per_page}" and save response as "{var}"` | When | parse | GET `/users/list?page=…&per_page=…` — string-typed so rows can pass `abc`, `-5` |
| `Send GET users list request with query "{query}" and save response as "{var}"` | When | quoted | GET `/users/list` with a raw query string (repeated keys and empty values survive) |
| `Send GET users list request with query "{query}" and raw auth header "{header}" and save response as "{var}"` | When | quoted | Same, with a verbatim `Authorization` value |
| `Send GET users list request with query "{query}" and token "{token_key}" and save response as "{var}"` | When | quoted | Same, with `Bearer <token>` |
| `Assert users list total_pages matches total and per_page in "{var}"` | Then | parse | `total_pages == ceil(total / per_page)` |
| `Assert users list is not empty in "{var}"` | Then | parse | `UsersListResponse` contract and `users` non-empty |
| `Assert users list items have no "{field}" field in "{var}"` | Then | parse | No `users[]` item has the field |

### User exists


| Step | Keyword | Parser | Meaning |
|---|---|---|---|
| `Send HEAD exists request for "{id_key}" and save response as "{var}"` | When | parse | HEAD `/users/exists/:id` |
| `Send GET exists request for "{id_key}" and save response as "{var}"` | When | parse | GET `/users/exists/:id` |

### Update (PUT)


| Step | Keyword | Parser | Meaning |
|---|---|---|---|
| `Update user "{id_key}" with token "{token_key}" and save response as "{var}"` | When | parse | PUT `/users/update/:id` with a body from context keys (no password) and `Bearer <token>` |
| `Update user "{id_key}" with raw body "{raw}" token "{token_key}" and save response as "{var}"` | When | parse | PUT with literal JSON and `Bearer <token>` |
| `Update user "{id_key}" with raw auth header "{header}" and save response as "{var}"` | When | parse | PUT a random valid body with a verbatim `Authorization` value |
| `Update user "{id_key}" with no auth token and save response as "{var}"` | When | parse | PUT a random valid body without `Authorization` |

### Patch (PATCH)


| Step | Keyword | Parser | Meaning |
|---|---|---|---|
| `Patch user "{id_key}" with field "{field}" value "{value}" token "{token_key}" and save response as "{var}"` | When | parse | PATCH `/users/patch/:id` with `{field: value}` (value resolved from context) |
| `Patch user "{id_key}" with raw body "{raw}" token "{token_key}" and save response as "{var}"` | When | parse | PATCH with literal JSON |
| `Patch user "{id_key}" with empty body token "{token_key}" and save response as "{var}"` | When | parse | PATCH with `{}` |
| `Patch user "{id_key}" with raw auth header "{header}" and save response as "{var}"` | When | parse | PATCH a random username with a verbatim `Authorization` value |
| `Patch user "{id_key}" with no auth token and save response as "{var}"` | When | parse | PATCH a random username without `Authorization` |

### Delete


| Step | Keyword | Parser | Meaning |
|---|---|---|---|
| `Delete user "{id_key}" with token "{token_key}" and save response as "{var}"` | When | parse | DELETE `/users/delete/:id` with `Bearer <token>` |
| `Delete user "{id_key}" with raw auth header "{header}" and save response as "{var}"` | When | parse | DELETE with a verbatim `Authorization` value |
| `Delete user "{id_key}" with no auth token and save response as "{var}"` | When | parse | DELETE without `Authorization` |

### Login / logout


| Step | Keyword | Parser | Meaning |
|---|---|---|---|
| `Login with "{email_key}" and "{password_key}" and save response as "{var}"` | When | parse | POST `/login` with email/password resolved from context (`LoginReq`) |
| `Login with raw body "{raw}" and save response as "{var}"` | When | parse | POST `/login` with literal JSON |
| `Logout user "{id_key}" with token "{token_key}" and save response as "{var}"` | When | parse | POST `/users/logout/:id` (no body) with `Bearer <token>` |
| `Logout user "{id_key}" with raw auth header "{header}" and save response as "{var}"` | When | parse | Logout with a verbatim `Authorization` value |
| `Logout user "{id_key}" with no auth token and save response as "{var}"` | When | parse | Logout without `Authorization` |

---

## admin_steps.py (9)

`/admin/*` (stats, users list, role change, delete). The `"{route}"` matrix steps take one of `stats`, `users`, `set role`, `delete user` — any target id is used, since auth and role checks run first.


### Auth matrix (route by name)


| Step | Keyword | Parser | Meaning |
|---|---|---|---|
| `Send admin "{route}" request with no auth token and save response as "{var}"` | When | quoted | Call the named admin route without `Authorization` |
| `Send admin "{route}" request with raw auth header "{header}" and save response as "{var}"` | When | quoted | Call the named admin route with a verbatim `Authorization` value (`${key}` interpolated) |
| `Send admin "{route}" request with token "{token_key}" and save response as "{var}"` | When | quoted | Call the named admin route with `Bearer <token>` |

### Routes


| Step | Keyword | Parser | Meaning |
|---|---|---|---|
| `Get admin stats with token "{token_key}" and save response as "{var}"` | When | parse | GET `/admin/stats` |
| `Get admin users with query "{query}" and token "{token_key}" and save response as "{var}"` | When | quoted | GET `/admin/users` with a raw query string |
| `Set role "{role}" for user "{id_key}" with token "{token_key}" and save response as "{var}"` | When | quoted | PATCH `/admin/users/:id/role` with `{role}` (`SetRoleReq`) |
| `Set role for user "{id_key}" with raw body "{raw}" token "{token_key}" and save response as "{var}"` | When | parse | PATCH role with literal JSON |
| `Admin delete user "{id_key}" with token "{token_key}" and save response as "{var}"` | When | parse | DELETE `/admin/users/:id` |
| `Assert admin stats are consistent in "{var}"` | Then | parse | `AdminStatsResponse` contract; `by_role` sums to `total`, `with_active_token` in range, ≥ 1 admin |

---

## auth_steps.py (21)

Authentication schemes other than the opaque user token: HTTP Basic, JWT (`/jwt/*`), Store personas.


### HTTP Basic (`GET /auth/basic`, non-standard error shape `{error, message}`)


| Step | Keyword | Parser | Meaning |
|---|---|---|---|
| `Send GET basic auth request with no auth header and save as "{var}"` | When | parse | GET `/auth/basic` without `Authorization` |
| `Send GET basic auth request with credentials "{user_pass}" and save as "{var}"` | When | parse | GET `/auth/basic` with `Basic base64(user:pass)` — argument is `user:pass` |
| `Send GET basic auth request with raw auth header "{header}" and save as "{var}"` | When | parse | GET `/auth/basic` with a verbatim `Authorization` value |

### JWT setup


| Step | Keyword | Parser | Meaning |
|---|---|---|---|
| `a shared JWT session` | Given | exact | Reuse the run-wide JWT session; saves `jwtUserId`, `jwtEmail`, `jwtOpaqueToken`, `jwtAccess`, `jwtRefresh`, `jwtExpiredAccess` (see [Scenario Context](Scenario-Context#shared-jwt-session)) |
| `Craft "{kind}" JWT from "{src_key}" and save as "{dest_key}"` | any | quoted | Derive a tampered token from a genuine one (`jwt_tools.craft`: `wrong secret`, `tampered payload`, `alg none`, `alg HS512`, `forged expired`, `one segment`, `garbage`, `opaque`, …) |

### `/jwt/login`


| Step | Keyword | Parser | Meaning |
|---|---|---|---|
| `JWT login with "{email_key}" and "{password_key}" and save response as "{var}"` | When | quoted | POST `/jwt/login` with email/password from context |
| `JWT login with "{email_key}" and "{password_key}" and access ttl "{ttl}" and save response as "{var}"` | When | quoted | Same, with `access_ttl_seconds` (sent as an int) |
| `JWT login with raw body "{raw}" and save response as "{var}"` | When | parse | POST `/jwt/login` with literal JSON |
| `Send JWT "{endpoint}" request with an oversized body and save response as "{var}"` | When | quoted | `login` / `refresh` / `decode` with a body one byte over the JWT body limit (413) |

### `/jwt/me`


| Step | Keyword | Parser | Meaning |
|---|---|---|---|
| `Get JWT me with token "{token_key}" and save response as "{var}"` | When | quoted | GET `/jwt/me` with `Bearer <token>` |
| `Get JWT me with raw auth header "{header}" and save response as "{var}"` | When | quoted | GET `/jwt/me` with a verbatim `Authorization` value |
| `Get JWT me with no auth token and save response as "{var}"` | When | parse | GET `/jwt/me` without `Authorization` |

### `/jwt/refresh`


| Step | Keyword | Parser | Meaning |
|---|---|---|---|
| `Refresh JWT with token "{token_key}" and save response as "{var}"` | When | quoted | POST `/jwt/refresh` with `{refresh_token}` in the body |
| `Refresh JWT with token "{token_key}" in the Authorization header only and save response as "{var}"` | When | quoted | POST `/jwt/refresh` with `{}` and the token only as `Bearer` |
| `Refresh JWT with raw body "{raw}" and save response as "{var}"` | When | parse | POST `/jwt/refresh` with literal JSON |

### `/jwt/decode`


| Step | Keyword | Parser | Meaning |
|---|---|---|---|
| `Decode JWT "{token_key}" and save response as "{var}"` | When | quoted | POST `/jwt/decode` with `{token}` |
| `Decode JWT with raw body "{raw}" and save response as "{var}"` | When | parse | POST `/jwt/decode` with literal JSON |

### Local claim checks


| Step | Keyword | Parser | Meaning |
|---|---|---|---|
| `Assert JWT "{token_key}" has claim "{claim}" equals "{expected}"` | Then | quoted | Local (unverified) decode: claim text equals `expected` (resolved from context) |
| `Assert JWT "{token_key}" lifetime is {seconds:d} seconds` | Then | parse | Local decode: `exp - iat` equals `seconds` |

### `/store/login`


| Step | Keyword | Parser | Meaning |
|---|---|---|---|
| `Store login as "{username}" with password "{password}" and save response as "{var}"` | When | quoted | POST `/store/login` with persona username/password |
| `Store login with raw body "{raw}" and save response as "{var}"` | When | parse | POST `/store/login` with literal JSON |

---

## mail_steps.py (14)

Temporary mailboxes, messages and the SMTP response simulator (`/mail/*`).


### Mailbox


| Step | Keyword | Parser | Meaning |
|---|---|---|---|
| `Create mailbox and save response as "{var}"` | When | parse | POST `/mail/create` with `{}` |
| `Create mailbox with domain "{domain}" and save response as "{var}"` | When | quoted | POST with a literal `domain` |
| `Create mailbox with local_part "{local_part}" and save response as "{var}"` | When | quoted | POST with `local_part` (context key or literal) |
| `Create mailbox with domain "{domain}" local_part "{local_part}" and save response as "{var}"` | When | quoted | POST with both |
| `Get mailbox with token "{token_key}" and save response as "{var}"` | When | parse | GET `/mail/:token` |
| `Delete mailbox with token "{token_key}" and save response as "{var}"` | When | parse | DELETE `/mail/:token` |

### Messages


| Step | Keyword | Parser | Meaning |
|---|---|---|---|
| `Get messages for token "{token_key}" and save response as "{var}"` | When | parse | GET `/mail/:token/messages` |
| `Get message "{msg_id_key}" for token "{token_key}" and save response as "{var}"` | When | parse | GET `/mail/:token/messages/:id` |
| `Send message to token "{token_key}" from "{from_key}" subject "{subject_key}" body "{body_key}" and save response as "{var}"` | When | parse | POST `/mail/:token/send` with from/subject/body from context (`SendMessageReq`) |
| `Send message to token "{token_key}" with raw body "{raw}" and save response as "{var}"` | When | parse | POST `/mail/:token/send` with literal JSON |

### SMTP response simulator (`send-to`)


| Step | Keyword | Parser | Meaning |
|---|---|---|---|
| `Send to "{to_key}" from mailbox "{token_key}" and save response as "{var}"` | When | quoted | POST `/mail/:token/send-to` with `{to}` (`SendToReq`) |
| `Send to "{to_key}" from mailbox "{token_key}" with subject "{subject}" and save response as "{var}"` | When | quoted | Same, with a literal subject and a fixed body |
| `Send to from mailbox "{token_key}" with raw body "{raw}" and save response as "{var}"` | When | parse | POST `send-to` with literal JSON |

### Assertions


| Step | Keyword | Parser | Meaning |
|---|---|---|---|
| `Assert messages list "{var}" items have no full body` | Then | parse | Every list item has `body_preview` and none has `body` / `html_body` / `headers` |

---

## files_steps.py (19)

`/files/*`. `"{name}"` is a sample from `play_api.utils.samples` (`tiny.png`, `tiny.pdf`, `note.txt`, `data.csv`, `data.json`, `fake.png`, `program.exe`, `noextension`, `empty.txt`, `exactly-5mib.txt`, …). Every 201 upload is deleted after the scenario. "anonymously" = no header = a valid ownerless upload, not an auth failure.


### Upload


| Step | Keyword | Parser | Meaning |
|---|---|---|---|
| `Upload sample "{name}" with token "{token_key}" and save response as "{var}"` | When | quoted | POST `/files/upload` (multipart) owned by the token's user |
| `Upload sample "{name}" anonymously and save response as "{var}"` | When | quoted | Ownerless upload |
| `Upload sample "{name}" declared as "{content_type}" anonymously and save response as "{var}"` | When | quoted | Ownerless upload with a different declared part Content-Type |
| `Upload sample "{name}" with description "{desc_key}" anonymously and save response as "{var}"` | When | quoted | Ownerless upload with a `description` form field (context key or literal) |
| `Upload sample "{name}" in multipart field "{field}" anonymously and save response as "{var}"` | When | quoted | Ownerless upload with the file in another multipart field name |
| `Upload sample "{name}" with raw auth header "{header}" and save response as "{var}"` | When | quoted | Upload with a verbatim `Authorization` value |
| `Upload a multipart body without a file part and save response as "{var}"` | When | parse | Multipart body with only a `description` field |
| `Upload a JSON body instead of multipart and save response as "{var}"` | When | parse | JSON body instead of multipart |

### List / metadata / download / delete


| Step | Keyword | Parser | Meaning |
|---|---|---|---|
| `List my files with token "{token_key}" and save response as "{var}"` | When | quoted | GET `/files` with `Bearer <token>` |
| `List my files with query "{query}" and token "{token_key}" and save response as "{var}"` | When | quoted | Same, with a raw query string |
| `List my files with no auth token and save response as "{var}"` | When | parse | GET `/files` without `Authorization` |
| `Get file "{id_key}" metadata and save response as "{var}"` | When | quoted | GET `/files/:id` |
| `Get file "{id_key}" metadata with raw auth header "{header}" and save response as "{var}"` | When | quoted | GET `/files/:id` with a verbatim `Authorization` value |
| `Download file "{id_key}" and save response as "{var}"` | When | quoted | GET `/files/:id/download` |
| `Download file "{id_key}" with query "{query}" and save response as "{var}"` | When | quoted | Download with a raw query string |
| `Delete file "{id_key}" with token "{token_key}" and save response as "{var}"` | When | quoted | DELETE `/files/:id` with `Bearer <token>` |
| `Delete file "{id_key}" anonymously and save response as "{var}"` | When | quoted | DELETE `/files/:id` without `Authorization` |

### Byte-level assertions


| Step | Keyword | Parser | Meaning |
|---|---|---|---|
| `Assert response "{var}" body equals sample "{name}"` | Then | quoted | Downloaded bytes equal the sample's bytes |
| `Assert field "{field}" equals the size of sample "{name}" in response "{var}"` | Then | quoted | Body field equals the sample's byte length |

---

## webhooks_steps.py (14)

Webhook inboxes (`/webhooks/*`). Every created inbox is deleted after the scenario — the server allows 20 active inboxes per IP.


### Inbox


| Step | Keyword | Parser | Meaning |
|---|---|---|---|
| `Create webhook inbox and save response as "{var}"` | When | parse | POST `/webhooks/inbox` (cleanup registered) |
| `Get webhook inbox "{token_key}" and save response as "{var}"` | When | quoted | GET `/webhooks/:token` |
| `Delete webhook inbox "{token_key}" and save response as "{var}"` | When | quoted | DELETE `/webhooks/:token` |

### Capture (ingest)


| Step | Keyword | Parser | Meaning |
|---|---|---|---|
| `Send "{method}" to webhook ingest "{ingest_key}" and save response as "{var}"` | When | quoted | Send `method` with no body to `/webhooks/in/:ingest_token` |
| `Send POST to webhook ingest "{ingest_key}" with JSON body "{raw}" and save response as "{var}"` | When | parse | POST a JSON body (quotes unescaped); the sent text is saved as `sentBody` |
| `Send POST to webhook ingest "{ingest_key}" with header "{name}" values "{first}" and "{second}" and query "{query}" and save response as "{var}"` | When | quoted | POST with one header sent twice and a raw query string |
| `Send POST to webhook ingest "{ingest_key}" with header "{name}" value "{value}" and save response as "{var}"` | When | quoted | POST with one extra header |
| `Send POST to webhook ingest "{ingest_key}" with a binary body and save response as "{var}"` | When | quoted | POST fixed binary bytes as `application/octet-stream` |
| `Send POST to webhook ingest "{ingest_key}" with a body of size "{size}" and save response as "{var}"` | When | quoted | POST a text body of size `64 KiB` or `64 KiB + 1` |
| `Send POST to webhook ingest "{ingest_key}" signed with "{secret_key}" as "{kind}" and save response as "{var}"` | When | quoted | POST a fixed JSON body with a signature header of `kind` (`valid`, `wrong hmac`, `stale timestamp`, `future timestamp`, `garbage`, `empty`, `none`) |

### Events


| Step | Keyword | Parser | Meaning |
|---|---|---|---|
| `List webhook events of "{token_key}" and save response as "{var}"` | When | quoted | GET `/webhooks/:token/events` |
| `List webhook events of "{token_key}" with query "{query}" and save response as "{var}"` | When | quoted | Same, with a raw query string |
| `Get webhook event "{event_key}" of "{token_key}" and save response as "{var}"` | When | quoted | GET `/webhooks/:token/events/:id` |
| `Assert field "{field}" is the base64 of the binary body in response "{var}"` | Then | quoted | Field base64-decodes to the binary body that was sent |

---

## bug_reports_steps.py (13)

`/bug-reports`. Bodies come from `factories.perfect_bug_report` / named `factories.bug_report` variants (see [Models Reference](Models-Reference#bug-reports)). "anonymously" = a valid unsaved submission (200).


| Step | Keyword | Parser | Meaning |
|---|---|---|---|
| `Submit a perfect "{bug_id}" bug report anonymously and save response as "{var}"` | When | quoted | POST a report that scores 100 for `bug_id`, without `Authorization` |
| `Submit a perfect "{bug_id}" bug report with token "{token_key}" and save response as "{var}"` | When | quoted | Same, with `Bearer <token>` (saved, gets `report_id`) |
| `Submit a "{bug_id}" bug report with severity "{severity}" anonymously and save response as "{var}"` | When | quoted | Perfect report with an overridden severity |
| `Submit a "{variant}" bug report anonymously and save response as "{var}"` | When | quoted | A named invalid/low-score variant (`zero score`, `missing bug_id`, `title 201 chars`, `21 steps`, `oversized body`, …) |
| `Submit a perfect "{bug_id}" bug report with raw auth header "{header}" and save response as "{var}"` | When | quoted | Perfect report with a verbatim `Authorization` value |
| `Submit a bug report with raw body "{raw}" anonymously and save response as "{var}"` | When | parse | POST literal JSON |
| `List my bug reports with token "{token_key}" and save response as "{var}"` | When | quoted | GET `/bug-reports` with `Bearer <token>` |
| `List my bug reports with query "{query}" and token "{token_key}" and save response as "{var}"` | When | quoted | Same, with a raw query string |
| `List my bug reports with no auth token and save response as "{var}"` | When | parse | GET `/bug-reports` without `Authorization` |
| `Get bug report "{id_key}" with token "{token_key}" and save response as "{var}"` | When | quoted | GET `/bug-reports/:id` with `Bearer <token>` |
| `Get bug report "{id_key}" with no auth token and save response as "{var}"` | When | quoted | GET `/bug-reports/:id` without `Authorization` |
| `Assert score criterion "{criterion}" is "{ok}" in response "{var}"` | Then | quoted | Feedback item for `criterion` has `ok` = `"true"`/`"false"` |
| `Assert every score criterion is "{ok}" in response "{var}"` | Then | quoted | All 5 criteria share the verdict; failed ones carry `params`, passed ones do not |

---

## buggy_steps.py (9)

`/buggy/*` — deliberately wrong endpoints. The scenarios pin the **wrong** values.


| Step | Keyword | Parser | Meaning |
|---|---|---|---|
| `Get buggy catalog and save response as "{var}"` | When | parse | GET `/buggy` |
| `Get buggy items with query "{query}" and save response as "{var}"` | When | quoted | GET `/buggy/items` with a raw query string |
| `Assert item ids are "{ids}" in response "{var}"` | Then | quoted | Item ids equal `ids` (`1..9`, `25`, or empty) |
| `Assert every buggy item costs its id times 1.25 in response "{var}"` | Then | parse | Every item's price equals id × 1.25 (Decimal comparison) |
| `Post buggy cart with items "{spec}" and save response as "{var}"` | When | quoted | POST `/buggy/cart/total`; spec `10x2, 5.50x3` = price × qty positions (`factories.cart`) |
| `Post buggy cart with {count:d} items and save response as "{var}"` | When | parse | Cart of `count` positions of price 1 × qty 1 |
| `Post buggy cart with raw body "{raw}" and save response as "{var}"` | When | parse | POST literal JSON |
| `Assert cart total is "{amount}" in response "{var}"` | Then | quoted | `total` parsed from the raw text with Decimal equals `amount` |
| `Get buggy schedule with query "{query}" and save response as "{var}"` | When | quoted | GET `/buggy/schedule` with a raw query string |

---

## chaos_steps.py (30)

`/chaos/*`. Delay/timeout steps store the outcome — the response **or** the client timeout exception — under the key and the wall time under `<key>Seconds`.


### Cache (conditional requests)


| Step | Keyword | Parser | Meaning |
|---|---|---|---|
| `Get chaos cache and save response as "{var}"` | When | parse | GET `/chaos/cache` |
| `Send "{method}" chaos cache request and save response as "{var}"` | When | quoted | `/chaos/cache` with another method |
| `Get chaos cache with header "{name}" value "{value}" and save response as "{var}"` | When | parse | GET with one header; `\"` in the value is unescaped (ETags carry quotes) |
| `Get chaos cache with If-None-Match "{etag}" and If-Modified-Since "{since}" and save response as "{var}"` | When | parse | GET with `If-None-Match` and `If-Modified-Since` |

### Delay / timeout


| Step | Keyword | Parser | Meaning |
|---|---|---|---|
| `Get chaos delay "{seconds}" and save response as "{var}"` | When | quoted | GET `/chaos/delay/:seconds` (timed) |
| `Get chaos delay "{seconds}" with a read timeout of {limit:d} second and save response as "{var}"` | When | parse | Same, with a client read timeout of `limit` s |
| `Get chaos timeout with query "{query}" and save response as "{var}"` | When | quoted | GET `/chaos/timeout` with a raw query string (timed) |
| `Get chaos timeout with query "{query}" and a read timeout of {limit:d} second and save response as "{var}"` | When | parse | Same, with a client read timeout |
| `Assert request "{var}" timed out` | Then | parse | The stored outcome is an `httpx.TimeoutException` |
| `Assert request "{var}" took between {low:d} and {high:d} seconds` | Then | parse | `<var>Seconds` is within `low..high` |

### Echo


| Step | Keyword | Parser | Meaning |
|---|---|---|---|
| `Send "{method}" chaos echo with query "{query}" and save response as "{var}"` | When | quoted | `/chaos/echo` with `method` and a raw query string |
| `Send GET chaos echo with header "{name}" value "{value}" and save response as "{var}"` | When | quoted | GET echo with one header (value resolved from context) |
| `Post chaos echo as "{content_type}" with body "{body}" and save response as "{var}"` | When | parse | POST echo with a Content-Type and a body (quotes unescaped); saved as `sentBody` |
| `Post chaos echo with the bytes "{hex_bytes}" and save response as "{var}"` | When | quoted | POST echo with hex-decoded bytes as `application/octet-stream` |
| `Post chaos echo with a text body of {size:d} bytes and save response as "{var}"` | When | parse | POST echo with a `size`-byte text body |

### Flaky


| Step | Keyword | Parser | Meaning |
|---|---|---|---|
| `Get chaos flaky with query "{query}" and save response as "{var}"` | any | quoted | GET `/chaos/flaky` with a raw query string |
| `Get chaos flaky sequence with query "{query}" and save response as "{var}"` | any | quoted | GET `/chaos/flaky/sequence` (the planned statuses) |
| `Get chaos flaky step "{index}" with query "{query}" and save response as "{var}"` | any | quoted | GET `/chaos/flaky/step/:index` |
| `Assert flaky plan statuses are "{statuses}" in response "{var}"` | Then | quoted | `steps[].status` equals the comma-separated list |
| `Retry chaos flaky steps of plan "{plan_var}" with query "{query}" until success and save as "{key}"` | When | quoted | Replay a saved plan step by step; each attempt must return its planned status; saves the attempt count |

### Gzip


| Step | Keyword | Parser | Meaning |
|---|---|---|---|
| `Get chaos gzip with Accept-Encoding "{encoding}" and save response as "{var}"` | When | quoted | GET `/chaos/gzip` with `Accept-Encoding` |
| `Read the raw chaos gzip body with Accept-Encoding "{encoding}" and save its first bytes as "{key}"` | When | quoted | Stream `/chaos/gzip` and save the first 2 bytes on the wire as hex |

### Redirect


| Step | Keyword | Parser | Meaning |
|---|---|---|---|
| `Send "{method}" chaos redirect "{hops}" with query "{query}" and save response as "{var}"` | When | quoted | `/chaos/redirect/:hops` without following |
| `Send "{method}" chaos redirect "{hops}" with query "{query}" and body "{body}" following redirects and save response as "{var}"` | When | quoted | Same, following redirects, with an optional body (`""` = none) |
| `Send "{method}" directly to chaos redirect done and save response as "{var}"` | When | quoted | `method` straight to `/chaos/redirect/done` |
| `Post directly to chaos redirect done a body of {size:d} bytes and save response as "{var}"` | When | parse | POST `/chaos/redirect/done` with a `size`-byte body |
| `Assert response "{var}" followed {hops:d} redirects` | Then | parse | `len(response.history)` equals `hops` |

### Status


| Step | Keyword | Parser | Meaning |
|---|---|---|---|
| `Get chaos status "{code}" and save response as "{var}"` | When | quoted | GET `/chaos/status/:code` |
| `Assert response "{var}" is plain text "{text}"` | Then | quoted | Plain-text response with exactly `text` |
| `Assert response "{var}" is a Cloudflare error page for status {code:d}` | Then | parse | Cloudflare replaced the origin body for status `code` |

---

## challenges_steps.py (12)

`/challenges/*`. A solve flow uses the ordinary user steps on the sandbox user that `start` hands out. The `"{route}"` matrix steps take `progress`, `start`, `verify` or `reveal`.


| Step | Keyword | Parser | Meaning |
|---|---|---|---|
| `List challenges with query "{query}" and save response as "{var}"` | When | quoted | GET `/challenges` with a raw query string |
| `Get hints of challenge "{challenge_id}" and save response as "{var}"` | When | quoted | GET `/challenges/:id/hints` |
| `Get challenge progress with token "{token_key}" and save response as "{var}"` | When | quoted | GET `/challenges/progress` with `Bearer <token>` |
| `Send challenge "{route}" request for "{challenge_id}" with no auth token and save response as "{var}"` | When | quoted | Call the named route without `Authorization` |
| `Send challenge "{route}" request for "{challenge_id}" with raw auth header "{header}" and save response as "{var}"` | When | quoted | Call the named route with a verbatim `Authorization` value |
| `Start challenge "{challenge_id}" with token "{token_key}" and save response as "{var}"` | When | quoted | POST `/challenges/:id/start` |
| `Start challenge "{challenge_id}" with query "{query}" and token "{token_key}" and save response as "{var}"` | When | quoted | Same, with a raw query string |
| `Extract the sandbox from "{var}"` | any | quoted | From a fresh (201) start save `sandboxId`, `sandboxToken`, `sandboxEmail`, `sandboxPassword` |
| `Verify challenge "{challenge_id}" with token "{token_key}" and save response as "{var}"` | When | quoted | POST `/challenges/:id/verify` |
| `Verify challenge "{challenge_id}" with raw body "{raw}" and token "{token_key}" and save response as "{var}"` | When | parse | Verify with literal JSON |
| `Reveal hint {level:d} of challenge "{challenge_id}" with token "{token_key}" and save response as "{var}"` | When | parse | POST `/challenges/:id/hints/reveal` with `{level}` |
| `Reveal a hint of challenge "{challenge_id}" with raw body "{raw}" and token "{token_key}" and save response as "{var}"` | When | parse | Reveal with literal JSON |

---

## system_steps.py (7)

Health, OPTIONS, the downloadable API descriptions and reCAPTCHA verification.


| Step | Keyword | Parser | Meaning |
|---|---|---|---|
| `Send GET health request and save as "{var}"` | When | parse | GET `/health` |
| `Send GET health request with X-Request-ID "{request_id_key}" and save as "{var}"` | When | parse | GET `/health` with `X-Request-ID` (resolved from context) |
| `Send OPTIONS users request and save response as "{var}"` | When | parse | OPTIONS `/users/options` (live: 204, empty body) |
| `Download the API document "{name}" and save response as "{var}"` | When | quoted | GET one of `OpenAPI JSON`, `OpenAPI YAML`, `Postman collection`, `Postman environment` |
| `Download the API document "{name}" with query "{query}" and save response as "{var}"` | When | quoted | Same, with a raw query string |
| `Assert Postman variable "{key}" is defined in response "{var}"` | Then | quoted | The collection's `variable[]` defines `key` |
| `Verify reCAPTCHA with raw body "{raw}" and save response as "{var}"` | When | parse | POST `/verify-recaptcha` with literal JSON (envelope `{success, error_codes}`) |

---

## realtime_steps.py (10)

Server-Sent Events and the WebSocket echo. Values saved here are parsed events / frames, not `httpx.Response`s (except the two `save response` steps).


### Server-Sent Events


| Step | Keyword | Parser | Meaning |
|---|---|---|---|
| `Stream SSE progress with query "{query}" and save the events as "{key}"` | When | quoted | Read the whole `/sse/progress` stream; save the parsed events list |
| `Request SSE progress with query "{query}" and save response as "{var}"` | When | quoted | Non-streaming GET `/sse/progress` (for 400 answers) |
| `Assert SSE "{key}" has {count:d} progress events counting up to 100 percent` | Then | parse | `count` progress events, steps 1..count, last at 100 % |
| `Assert SSE "{key}" ends with a done event with status "{status}" and total {total:d}` | Then | parse | Last event is `done` with `status` and `total` |

### WebSocket


| Step | Keyword | Parser | Meaning |
|---|---|---|---|
| `Open the WebSocket echo and save the welcome as "{key}"` | When | parse | Connect to `/ws/echo` (closed after the scenario), keep it as `websocket`, save the welcome JSON |
| `Send the text "{text}" over the WebSocket and save the reply as "{key}"` | When | quoted | Send a text frame on the open socket; save the reply |
| `Send the bytes "{hex_bytes}" over the WebSocket and save the reply as "{key}"` | When | quoted | Send hex-decoded bytes; reply must be binary; saved as hex |
| `Assert WebSocket welcome "{key}" field "{field}" equals "{expected}"` | Then | quoted | Welcome field (lower-cased text) equals `expected` |
| `Assert WebSocket welcome "{key}" field "{field}" starts with "{prefix}"` | Then | quoted | Welcome field starts with `prefix` |
| `Send a plain GET to the WebSocket echo and save response as "{var}"` | When | parse | Plain HTTP GET to `/ws/echo` without Upgrade (426) |

---

## Adding a new step

1. Write the Gherkin first — the feature file is the spec, so phrase the step the way a reader of the scenario would.
2. Put the definition in the module of its domain. Use `quoted('… "{name}" …')` when every argument is a quoted string; `parsers.parse` when the phrase has an `{n:d}` integer or a raw-body argument; `parsers.re` only when an argument may be empty and `quoted()` does not fit; `@step` only when the features use the text after more than one keyword.
3. Keep the step thin: resolve arguments (`ctx.str`, `ctx.render`), pick a body (`models.requests` / `models.factories`), call a service in `play_api.services`, `ctx.save(var, response)`. Checks go through the contracts / helpers in `play_api.models.responses` and `play_api.assertions`. Anything the step creates server-side gets a cleanup (`support.save_created` or `ctx.defer`).
4. `uv run python tools/check_steps.py` must report 0 missing, 0 ambiguous (it also lists unused definitions).
