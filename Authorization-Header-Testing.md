# Authorization Header Testing

The API has four authentication schemes — opaque Bearer tokens (`usr_<unix>_<32 hex>`), JWTs, HTTP Basic and the store persona login — plus an admin role on top of the opaque tokens. A test that sends `Bearer fake_token` and asserts only `401` passes for the wrong reason as soon as two branches share a status. The framework therefore builds every header variant explicitly and **every negative scenario asserts the `error.code`** as well as the status.

---

## Header Builders: `src/play_api/api/auth.py`

```python
def bearer(token: str | None) -> Headers:   # "Bearer <token>" (a value already starting with "Bearer " is kept)
def raw(value: str) -> Headers:             # the value verbatim — malformed on purpose
def none() -> Headers:                      # no Authorization header at all
def basic(user_pass: str) -> Headers:       # "Basic " + base64("user:pass")
```

`bearer(None)` raises `ValueError` — a missing context key never silently becomes "no header".

Steps reach them through two helpers in `tests/steps/support.py`, which resolve context keys first:

```python
def bearer(ctx, token_key):    # auth.bearer(ctx.str(token_key))
def raw_header(ctx, header):   # auth.raw(ctx.render(header)) — `${key}` is interpolated: "bearer ${token}"
```

| Gherkin phrasing | Header sent | Typical expectation |
|---|---|---|
| `… with token "token" …` | `Authorization: Bearer <resolved token>` | 401 `INVALID_TOKEN` (unknown / revoked) or 403 `FORBIDDEN` (valid, another account) |
| `… with raw auth header "Basic dXNlcjpwYXNz" …` | value as written, `${key}` interpolated | 401 `INVALID_TOKEN_FORMAT` (or `INVALID_TOKEN` if well-formed, e.g. `Bearer notarealtoken`) |
| `… with no auth token …` | *(no header)* | 401 `MISSING_TOKEN` |

Available on `Update user`, `Patch user`, `Delete user`, `Logout user`, `Send GET user request` and the domain steps of admin, files, bug reports, challenges and JWT — see the [Step Definitions Reference](Step-Definitions-Reference). Auth-matrix outlines (admin, challenges) address protected routes by name through `support.route_call()`, so one outline row covers one route with any credentials.

```gherkin
When Patch user "userId" with no auth token and save response as "response"
Then Get and check status code 401 from "response"
And Assert error code is "MISSING_TOKEN" in response "response"
```

---

## Opaque-Token Middleware Order

The mutating user endpoints (`PUT /users/update/:id`, `PATCH /users/patch/:id`, `DELETE /users/delete/:id`, `POST /users/logout/:id`) check, **in this order**:

| Step | Condition | Response |
|---|---|---|
| 1 | `Authorization` header missing | 401 `MISSING_TOKEN` |
| 2 | Header present but not `Bearer <token>` (`Bearer `, `Bearer`, `Basic …`, no prefix) | 401 `INVALID_TOKEN_FORMAT` |
| 3 | `:id` path param empty | 400 `MISSING_USER_ID` |
| 4 | Token unknown, revoked on logout or expired | 401 `INVALID_TOKEN` |
| 5 | Token valid but belongs to **another** user | 403 `FORBIDDEN` |

Step 5 is "Feature 17" (live since 2026-10-23): **401 = credential not accepted, 403 = accepted but not permitted.** Before that change a foreign valid token answered 401 `INVALID_TOKEN`; the features were updated and `tools/spec_drift.py` now reports such a spec change directly (see [Spec Drift & Coverage](Spec-Drift-and-Coverage)).

### 401 vs 403 — what the features pin down

| Case | Expected | Where |
|---|---|---|
| Another user's valid token on PUT / PATCH / DELETE / logout | 403 `FORBIDDEN` | Update / Patch / Delete / Logout / TokenSecurity |
| Valid token + a **non-existent** id (live, a malformed id answers the same) | 403 `FORBIDDEN`, never 404 — ids cannot be probed | UpdateUserTests, DeleteUserTests |
| Another user's token + an invalid body | 403 — ownership is checked before body validation | UpdateUserTests |
| An admin token on another user's account | 403 — no write override | UpdateUserTests |
| Foreign logout attempt | 403, and the target's own token keeps working | LogoutTests |
| No valid token at all on a non-existent user | 401 `INVALID_TOKEN` | Patch / Delete / Logout / Update |

### Reads: public, but a present bad header is refused

`GET /users/get/{id}` and `GET /users/list` stay public — without a header they answer 200. A **present** header is validated, not ignored (`OptionalAuthReadTests.feature`, 17 scenarios):

| Header on a read | Response |
|---|---|
| none | 200 |
| `Bearer`, `Basic abc`, the token without prefix, lowercase `bearer <token>`, `Bearer <token> x` | 401 `INVALID_TOKEN_FORMAT` |
| unknown token, revoked token (after logout), old token after re-login | 401 `INVALID_TOKEN` |
| bad token + malformed id / bad list params | 401 — the header is checked before the id and the query |
| another user's valid token | 200 — **never 403 on a read** |
| valid token + non-existent id | 404 `USER_NOT_FOUND` |

Only the **owner** sees `metadata.last_login_ip`; another user's token — an admin's included — gets the user without it.

---

## Admin Scoping

`POST /users/create-admin` takes a seed code (`play-qa-admin`, published in the UI on purpose — every student can get an admin). What keeps it safe is the data boundary, which `AdminTests.feature` and `CreateAdminTests.feature` pin down:

| Case | Response |
|---|---|
| `/admin/*` without a token / malformed header / unknown token | 401 `MISSING_TOKEN` / `INVALID_TOKEN_FORMAT` / `INVALID_TOKEN` |
| `/admin/*` with a valid **non-admin** token (checked before scope and body) | 403 `ADMIN_REQUIRED` |
| Admin sets the role of / deletes **any** id but its own — foreign, non-existent or malformed | 403 `FORBIDDEN` (the documented 404 is unreachable) |
| Role body not `{"role":"user"\|"admin"}` | 400 `VALIDATION_ERROR` |
| create-admin: invalid body → wrong / empty / absent seed → duplicate email | 400 `VALIDATION_ERROR` → 403 `INVALID_SEED_CODE` → 409 `DUPLICATE_USER` |
| Public `/users/create` with `role` / `metadata.role` | ignored — always role `user` |

Self-demotion is irreversible: the same token loses admin access (each destructive scenario creates its own admin).

---

## JWT Error Ladder

`/jwt/me` checks header → length (8 KiB) → format → signature → expiry → claims → token type. The negative tokens are derived from a genuine one by `src/play_api/utils/jwt_tools.py::craft(kind, genuine)` (stdlib only — the server secret is unknown, so every crafted token has a wrong signature or is malformed on purpose):

| Token | `/jwt/me`, `/jwt/refresh` | `/jwt/decode` |
|---|---|---|
| no header (me) | 401 `MISSING_TOKEN` | — |
| malformed header, or not a JWT: one / two / four segments, garbage, padded, bad base64, non-JSON payload, > 8 KiB, an opaque `usr_…` token | 401 `INVALID_TOKEN_FORMAT` | 400 `INVALID_JWT_FORMAT` |
| wrong secret, tampered payload, `alg: none`, `alg: HS512`, forged expired | 401 `INVALID_SIGNATURE` (signature before expiry) | 200, `signature_valid: false` |
| genuine but expired | 401 `TOKEN_EXPIRED` (expiry before type) | 200, `expired: true` |
| refresh token on me / access token on refresh | 401 `WRONG_TOKEN_TYPE` | — |

Notes: the refresh token travels in the **body** (`refresh_token`; an Authorization header is ignored — missing / empty → 400 `VALIDATION_ERROR`) and is reusable. A JWT on an opaque-token endpoint (`/users/get`) → 401 `INVALID_TOKEN`: the schemes never mix. JWTs over ~12 KB in a header hit a Cloudflare 520 before the API, so the `oversized` token is ≈ 8.4 KiB. `INVALID_TOKEN` with a genuine signature but bad claims is not reachable from outside. The shared token pair these scenarios use is described in [Rate Limiting & Pacing](Rate-Limiting-and-Pacing#shared-jwt-session--saving-the-jwtlogin-budget).

---

## `TokenSecurityTests.feature` (12 scenarios)

Guards against auth-bypass and cross-account (IDOR) defects on PUT / PATCH / DELETE / logout. All `@Negative`, severity `critical`.

| Group | Rows | Expected |
|---|---|---|
| Empty `Bearer ` token | PATCH, PUT, DELETE, logout | 401 `INVALID_TOKEN_FORMAT` |
| Logged-out attacker vs **another** account (attacker logs out, attacks the victim with `Bearer `) | DELETE, PATCH | 401 `INVALID_TOKEN_FORMAT` |
| Malformed header outline (PATCH) | `Bearer notarealtoken` → `INVALID_TOKEN` · `deadbeefdeadbeef` → `INVALID_TOKEN_FORMAT` · `Basic dXNlcjpwYXNz` → `INVALID_TOKEN_FORMAT` · `Bearer` → `INVALID_TOKEN_FORMAT` · `Bearer 000000000000` → `INVALID_TOKEN` | 401 |
| Valid token of user B used against user A (logout) | 1 | 403 `FORBIDDEN` |

### The "empty Bearer bypass" report
An `Authorization: Bearer ` header (empty token, trailing space) was once suspected of bypassing auth. Verified against the live API: it is rejected with `401 INVALID_TOKEN_FORMAT`. The scenarios above are green regression guards — a silent 200/204 would fail them. `"Bearer "` lives in the step text, not in an Examples cell, because Gherkin trims table cells.

### Wire-level note (h11 header trim)
httpx's HTTP/1.1 layer (h11) *refuses* to send a header value with surrounding whitespace (`LocalProtocolError: Illegal header value b'Bearer '`), because RFC 7230's field-value grammar excludes it — the request would never leave the client. `client.request()` therefore trims header values before sending (`_wire_headers()`), which is what browsers and mainstream HTTP clients do anyway, so `"Bearer "` reaches the middleware as `"Bearer"`. The Allure `Request Headers` attachment keeps the value as the step wrote it. Both spell `INVALID_TOKEN_FORMAT` on the server.

---

## Other Endpoints with a Present-Bad-Header Rule

The same principle — an absent header may mean "anonymous", a present bad one is a 401 — holds wherever auth is optional:

| Endpoint | No header | Present bad header |
|---|---|---|
| `POST /files/upload` | anonymous upload | 401 `INVALID_TOKEN` / `INVALID_TOKEN_FORMAT`, never a silent anonymous upload |
| `POST /bug-reports` | 200, scored but not saved | 401 before body validation |
| File metadata / download | public | header ignored |
| `/challenges/*` (auth required) | 401 `MISSING_TOKEN` | 401 — checked before the challenge id, even an unknown one |

A token-owned file deleted by anyone else, or with no token, answers 404 `FILE_NOT_FOUND` (not 401/403) — the same answer as a missing file.

---

## `BasicAuthTests.feature` (6 scenarios) — `GET /auth/basic`

A QA practice endpoint with hardcoded `admin` / `admin` credentials and a **non-standard** error shape (no `error.code`):

```json
{ "error": "Unauthorized", "message": "<reason>" }
```

| Request | Expected |
|---|---|
| `admin:admin` (`Basic YWRtaW46YWRtaW4=`) | 200, `success: true`, `user: "admin"` |
| no header | 401, `WWW-Authenticate: Basic realm=…`, message `Basic authentication required` |
| `admin:wrong` | 401, `Invalid username or password` |
| `Bearer sometoken` | 401, `Invalid authentication format` |
| `Basic !!!notbase64` | 401, `Invalid base64 encoding` |
| `Basic YWRtaW4=` (no colon) | 401, `Invalid credentials format` |

Steps live in `tests/steps/auth_steps.py`: `Send GET basic auth request with credentials "user:pass" …` (base64-encodes via `auth.basic()`), `… with raw auth header "…" …`, `… with no auth header …`.

---

## Store Persona Login — Lock Ordering

`POST /store/login` (SauceDemo personas, shared password `secret_sauce`) checks the **password before the lock**:

| Request | Response |
|---|---|
| `locked_out_user` + `secret_sauce` | 403 `USER_LOCKED_OUT`, "Sorry, this user has been locked out." |
| `locked_out_user` + a wrong password | 401 `INVALID_CREDENTIALS` — the lock is not revealed |
| wrong password / unknown user | the same 401 message for both |

Credentials are case- and whitespace-sensitive (a leading space is not trimmed). See `StoreLoginTests.feature`.
