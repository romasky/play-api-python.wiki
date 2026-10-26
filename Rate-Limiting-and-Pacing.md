# Rate Limiting & Pacing

## Server-Side Rate Limits

play-qa.com runs **per-IP token buckets** — one global bucket plus one per expensive endpoint. Verified live 2026-10-26 (`docs/API_REFERENCE.md` Part 2):

| Bucket | Endpoints | Refill | Burst |
|---|---|---|---|
| create-user | `POST /users/create`, `POST /users/create-admin`, `POST /challenges/{id}/start` (creates a sandbox user) — one shared bucket | 1 / 600 ms | 100 |
| login | `POST /login` | 1 / 12 s | 5 |
| jwt-login | `POST /jwt/login` — separate from `/login`; **every call counts, 400s included** | 1 / 12 s | 5 |
| jwt-decode | `POST /jwt/decode` | 1 / 2 s | 10 |
| upload | `POST /files/upload` | 10 / min | 5 |
| inbox | `POST /webhooks/inbox` | 10 / min | 5 |
| store login | `POST /store/login` | 30 / min | 10 |
| bug report | `POST /bug-reports` (400s count) | 30 / min | 10 |
| global | every route | 10 / s | 20 |

An exceeded bucket answers `429 RATE_LIMIT_EXCEEDED` in the standard error envelope. **No 429 carries `Retry-After` or `X-RateLimit-*`**, so a client cannot learn the budget from the response. Webhooks have a second 429 code, `TOO_MANY_INBOXES` (20 active inboxes per IP) — a quota, not a rate; every inbox scenario deletes its inbox afterwards.

---

## Pacing Strategy: per endpoint, in `src/play_api/pacing.py`

The framework **paces, never retries**. There is no retry-on-429 logic anywhere; a 429 is a test failure.

`pacing.py` holds one row per rate-limited endpoint — method, path regex under `/api/v1`, bucket name, minimum seconds between two calls:

```python
("POST", r"/users/create(-admin)?",   "create-user",   0.7),   # 1 per 600 ms, burst 100 (shared)
("POST", r"/challenges/[^/]+/start",  "create-user",   0.7),   # creates a sandbox user → same bucket
("POST", r"/login",                   "login",         12.5),  # 1 per 12 s, burst 5
("POST", r"/jwt/login",               "jwt-login",     12.5),  # separate bucket from /login; 400s count too
("POST", r"/jwt/decode",              "jwt-decode",    2.1),   # 1 per 2 s, burst 10
("POST", r"/files/upload",            "file-upload",   6.1),   # 10 per minute, burst 5
("POST", r"/webhooks/inbox",          "webhook-inbox", 6.1),   # 10 per minute, burst 5
("POST", r"/store/login",             "store-login",   2.1),   # 30 per minute, burst 10
("POST", r"/bug-reports",             "bug-report",    2.1),   # 30 per minute, burst 10; 400s count too
```

Each interval is the bucket's refill period plus a small margin. `throttle(method, path)` finds the matching row, and if the previous call to the **same bucket** was less than one interval ago it sleeps the remainder, then records the call time (`time.monotonic()`). Rows that share a bucket name share one clock — create-user, create-admin and challenge start are paced together.

`throttle()` is called inside the HTTP choke point, so nothing in the steps or services has to remember it:

- `client.request()` — every ordinary call, right before the request is sent (inside the Allure sub-step, so a pacing wait shows up as the sub-step's duration)
- `client.stream()` — the streaming variant (SSE)

### Why consuming at the refill rate never drains a bucket

A token bucket loses one token per call and gains one per refill period, up to the burst size. If two calls to the same bucket are always at least one refill period apart, every token spent is back before the next call — so a paced run never leaves a bucket emptier than it found it. Wall time stays proportional to the number of calls to *limited* endpoints, and **a scenario that never touches a limited endpoint never waits**.

The global bucket (10 / s, burst 20) has no row: the suite is single-threaded, one request at a time.

What pacing cannot protect against: another client on the same IP spending the same bucket (a second local run, a parallel pytest session). That is one reason `pytest-xdist` is not used — see below.

### Before: label-based sleeps (gone)

Earlier versions slept before *every scenario* by Allure label — 2 s for suite `User_Management`, 13 s for sub-suite `Login` — whether the scenario hit a limited endpoint or not. That fixture no longer exists; `tests/conftest.py` only wires step modules, the context, the label hook and `--epic`.

---

## Shared JWT Session — saving the `/jwt/login` budget

`/jwt/login` allows 5 calls per minute and **every call counts**, so paying one login per JWT scenario would cost 12.5 s each. Most `/jwt/me`, `/jwt/refresh` and `/jwt/decode` scenarios only *need* a valid token pair, so they share one:

```gherkin
Given a shared JWT session
```

`src/play_api/jwt_session.py::shared_jwt_session()` keeps a `JwtSession` in the run-wide `_g` store (the `global_ctx` fixture). The first caller creates a user, logs in once for a normal pair and once more with `access_ttl_seconds=1`, then waits 2 s so that short token is expired for good. The step saves:

| Context key | Value |
|---|---|
| `jwtUserId`, `jwtEmail`, `jwtOpaqueToken` | the session user and its opaque token |
| `jwtAccess`, `jwtRefresh` | the shared access / refresh pair |
| `jwtExpiredAccess` | a genuine but expired access token — every `TOKEN_EXPIRED` case shares it |

This is safe because the refresh token is reusable (not rotated) and access tokens live 900 s; the session is rebuilt after 600 s. Scenarios that test `/jwt/login` itself (lifetimes, validation, credentials) still log in and are paced at 12.5 s per call.

---

## No 429 Scenarios

There is deliberately no scenario that provokes a 429. The buckets are per IP and shared with every other scenario of the run — draining one to observe the 429 would make the following scenarios fail (or force long waits). The rate-limit behaviour is documented in `docs/API_REFERENCE.md` instead.

---

## Parallelism = CI Matrix, One IP per Job

`ScenarioContext` uses a global store and the buckets are per IP, so **do not add `pytest-xdist`** — parallel workers on one machine would share both. Parallelism comes from the CI matrix instead: six jobs, each selecting epics with `--epic` on its own GitHub-hosted runner, i.e. its own IP and its own rate-limit budget:

| Job | Epics |
|---|---|
| users | User_Lifecycle |
| auth | Authentication |
| admin-challenges-system | Administration, Challenges, System |
| files | File_Storage |
| webhooks | Webhooks |
| mail-bugs-chaos | Mail_Service, Bug_Hunting, Chaos_Engineering |

The workflow notes that wall time is dominated by `/login`, `/jwt/login`, uploads and inboxes — the slowest refill intervals. See [CI/CD](CI-CD) and [Tag Reference](Tag-Reference#selecting-by-epic---epic).

---

## Adding a Rate-Limited Endpoint

Add a row to `pacing._BUCKETS` — method, path regex, bucket name (reuse an existing name when the server shares the bucket), and the refill period plus a margin. Nothing else changes: every service already goes through `client.request()`.
