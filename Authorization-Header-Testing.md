# Authorization Header Testing

The mutating user endpoints (`PUT /users/update/:id`, `PATCH /users/patch/:id`, `DELETE /users/delete/:id`, `POST /users/logout/:id`) are protected by a Bearer-token middleware that checks, **in this order**:

| Step | Condition | Response |
|---|---|---|
| 1 | `Authorization` header missing | 401 `MISSING_TOKEN` |
| 2 | Header present but not `Bearer <token>` (`Bearer `, `Bearer`, `Basic …`, no prefix) | 401 `INVALID_TOKEN_FORMAT` |
| 3 | `:id` path param empty | 400 `MISSING_USER_ID` |
| 4 | Token does not match the user / revoked on logout | 401 `INVALID_TOKEN` |

A test that sends `Bearer fake_token` and asserts only `401` passes for the wrong reason (branch 4, not branch 1). The framework therefore exposes **three header variants** at the step layer and every negative scenario asserts the `error.code`.

---

## The three variants

Implemented once in `tests/steps/accounts_steps.py` and reused by every PUT / PATCH / DELETE / logout step:

```python
class auth:
    @staticmethod
    def bearer(ctx, token_key):            # normal path
        return {"Authorization": client.bearer_header(ctx.str(token_key))}

    @staticmethod
    def raw(value):                        # as written, bypasses bearer_header()
        return {"Authorization": value}

    @staticmethod
    def none():                            # no Authorization header at all
        return {}
```

| Gherkin phrasing | Header sent | Expected code |
|---|---|---|
| `… with token "token" …` | `Authorization: Bearer <resolved token>` | `INVALID_TOKEN` when the token is wrong / revoked / belongs to another user |
| `… with raw auth header "Basic dXNlcjpwYXNz" …` | value as written | `INVALID_TOKEN_FORMAT` (or `INVALID_TOKEN` if the value happens to be well-formed, e.g. `Bearer notarealtoken`) |
| `… with no auth token …` | *(no header)* | `MISSING_TOKEN` |

Available for: `Update user`, `Patch user`, `Delete user`, `Logout user` — see the [Step Definitions Reference](Step-Definitions-Reference#update-put).

```gherkin
When Patch user "userId" with no auth token and save response as "response"
Then Get and check status code 401 from "response"
And Assert error code is "MISSING_TOKEN" in response "response"

When Delete user "userId" with raw auth header "Bearer " and save response as "response"
Then Get and check status code 401 from "response"
And Assert error code is "INVALID_TOKEN_FORMAT" in response "response"
```

---

## `TokenSecurityTests.feature` (12 scenarios)

Guards against auth-bypass and cross-account (IDOR) defects. All `@Negative`, severity `critical`.

| Group | Scenarios | Expected |
|---|---|---|
| Empty `Bearer ` token | PATCH, PUT, DELETE, logout | 401 `INVALID_TOKEN_FORMAT` |
| Logged-out attacker vs **another** account (victim + attacker, attacker logs out, attacks victim with `Bearer `) | DELETE, PATCH | 401 `INVALID_TOKEN_FORMAT` |
| Malformed header outline (PATCH) | `Bearer notarealtoken` → `INVALID_TOKEN` · `deadbeefdeadbeef` → `INVALID_TOKEN_FORMAT` · `Basic dXNlcjpwYXNz` → `INVALID_TOKEN_FORMAT` · `Bearer` → `INVALID_TOKEN_FORMAT` · `Bearer 000000000000` → `INVALID_TOKEN` | 401 |
| Valid token of user B used against user A (logout) | 1 | 401 `INVALID_TOKEN` |

### The "empty Bearer bypass" report
An `Authorization: Bearer ` header (empty token, trailing space) was once suspected of bypassing auth. Verified against the live API: it is rejected with `401 INVALID_TOKEN_FORMAT`. The scenarios above are green regression guards — a silent 200/204 would fail them.

### Wire-level note — what Python changes
axios trims surrounding whitespace from header values, so the JS project always sent `"Bearer"` for `"Bearer "`. httpx does **not** trim — and its HTTP/1.1 layer (h11) goes further: it *refuses* to send a value with surrounding whitespace (`LocalProtocolError: Illegal header value b'Bearer '`), because RFC 7230's field-value grammar excludes it. The first full run of the port failed exactly these six scenarios.

`client.request()` therefore trims header values before sending — reproducing the JS wire behaviour — while the Allure `Request Headers` attachment keeps the value as the step wrote it. Both spell `INVALID_TOKEN_FORMAT` on the server.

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

Steps live in `tests/steps/basic_auth_steps.py`: `… with credentials "user:pass" …` (base64-encodes for you), `… with raw auth header "…" …`, `… with no auth header …`.
