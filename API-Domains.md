# API Domains

One section per Allure epic: the endpoints it covers, what the scenarios test, and the **live-vs-spec findings** — behaviour verified against https://www.play-qa.com (2026-10-26) that the Swagger spec does not state or states differently. The findings are the ground truth the features assert; the full contract with every error code is `docs/API_REFERENCE.md` (Part 2 for the domains added in 2026), the Swagger snapshot is `docs/openapi.json`.

All paths are under `/api/v1`. Operation counts are Swagger operations (79 in total, all called — see [Spec Drift & Coverage](Spec-Drift-and-Coverage)). Scenario counts per file: [Feature Files & Coverage](Feature-Files-and-Coverage).

**Findings that apply everywhere**

- No 429 carries `Retry-After` or `X-RateLimit-*` — the buckets are listed on [Rate Limiting & Pacing](Rate-Limiting-and-Pacing).
- Unrouted methods answer `404 text/plain "404 page not found"`, never 405 (HEAD `/health`, POST `/chaos/cache`, …).
- Cloudflare replaces the origin body of 502 / 504 / 520–526 with its own page — plain text, or HTML when the client accepts gzip (httpx always does). Those scenarios assert the status only (`is a Cloudflare error page`).
- `metadata` optional fields are omitted, not `null`; create returns nanosecond timestamps, GET returns milliseconds.

---

## User_Lifecycle — 9 operations, 189 scenarios

**Endpoints:** `POST /users/create` · `GET /users/list` · `GET /users/get/{id}` · `HEAD` + `GET /users/exists/{id}` · `OPTIONS /users/options` · `PUT /users/update/{id}` · `PATCH /users/patch/{id}` · `DELETE /users/delete/{id}`

**Tested:** creation with every optional field, enum and length boundary; reads with and without auth; the users list's `limit`, sort, filter and search with `X-Total-Count` and `Link`; full and partial updates; deletion verified via GET and HEAD; the ownership rules on every write.

**Features:** `CreateUserTests`, `ListUsersTests`, `ListUsersQueryTests`, `GetUserTests`, `OptionalAuthReadTests`, `UserExistsTests`, `OptionsTests`, `UpdateUserTests`, `PatchUserTests`, `DeleteUserTests`

**Live findings**

- **Feature 17:** a valid token of *another* user on PUT / PATCH / DELETE / logout → **403 `FORBIDDEN`** (since 2026-10-23; was 401), also for a non-existent or malformed id — never 404, so ids cannot be probed. Ownership is checked before body validation.
- Reads stay public, but a **present** bad header → 401 (`Bearer` / `Basic` / no prefix / lowercase → `INVALID_TOKEN_FORMAT`, unknown or revoked → `INVALID_TOKEN`), checked before the id. Only the owner sees `metadata.last_login_ip`. Details: [Authorization Header Testing](Authorization-Header-Testing#reads-public-but-a-present-bad-header-is-refused).
- `/users/list` validates page → limit → per_page → sort → filter → search; `limit` wins over `per_page` (both are validated); values > 100 are clamped; `Link` URLs are relative and rewrite `per_page` → `limit`; `settings.language:EN` is accepted.
- The users collection is shared with every other client (≈ 400 users). Exact counts are asserted only inside a filter that isolates the scenario's own user (`Generate unique country` + `filter=address.country:${country}`).
- `OPTIONS /users/options` → **204 with an empty body** (Cloudflare), not the documented 200 + JSON.
- `/users/create` silently ignores `role` / `metadata.role` — always role `user`.

---

## Authentication — 7 operations (+ `/auth/basic`), 128 scenarios

**Endpoints:** `POST /login` · `POST /users/logout/{id}` · `POST /jwt/login` · `GET /jwt/me` · `POST /jwt/refresh` · `POST /jwt/decode` · `POST /store/login` · `GET /auth/basic` (works live, not part of the Swagger spec)

**Tested:** opaque-token login, rotation and revocation; the authorization-header matrix on every write (`TokenSecurityTests`); JWT login, `me`, refresh and decode with forged, malformed, expired and wrong-type tokens; HTTP Basic; the SauceDemo store personas.

**Features:** `LoginTests`, `LogoutTests`, `TokenSecurityTests`, `BasicAuthTests`, `JwtLoginTests`, `JwtMeTests`, `JwtRefreshTests`, `JwtDecodeTests`, `StoreLoginTests`

**Live findings**

- Middleware order: no header → `MISSING_TOKEN`; `Bearer ` / `Bearer` / `Basic …` / no prefix → `INVALID_TOKEN_FORMAT`; any other `Bearer x` → `INVALID_TOKEN`.
- JWT: the refresh token is **not single-use**, travels in the body only (an Authorization header is ignored), and every refreshed access token gets 900 s whatever TTL the login asked for. `/jwt/login` has its own bucket and every call counts, 400s included.
- `/jwt/decode` format errors are **400 `INVALID_JWT_FORMAT`**, while `me` / `refresh` answer **401 `INVALID_TOKEN_FORMAT`** for the same tokens. decode always returns `signature_valid`, `expired`, `expires_at`, `issued_at` — `null`, never missing.
- JWTs larger than ~12 KB in a header get a Cloudflare 520 before reaching the API.
- A JWT login does not rotate the opaque token; the schemes never mix (a JWT on `/users/get` → 401 `INVALID_TOKEN`).
- Store: the lock is checked **after** the password (wrong password on `locked_out_user` → 401, not 403); `performance_glitch_user` takes ≈ 3 s.
- `GET /auth/basic` (admin/admin) has no error envelope: 401 bodies are `{error:"Unauthorized", message}` plus `WWW-Authenticate`.

The full error ladder is on [Authorization Header Testing](Authorization-Header-Testing#jwt-error-ladder).

---

## Administration — 5 operations, 55 scenarios

**Endpoints:** `POST /users/create-admin` · `GET /admin/stats` · `GET /admin/users` · `PATCH /admin/users/{id}/role` · `DELETE /admin/users/{id}`

**Tested:** the seed-code gate and its check order, the auth matrix on every admin route, `has_active_token`, the admin list's query validation, the own-account scope of role changes and deletes, irreversible self-demotion and self-delete.

**Features:** `CreateAdminTests`, `AdminTests`

**Live findings**

- The seed `play-qa-admin` is published in the UI on purpose. A wrong, absent or empty seed → 403 `INVALID_SEED_CODE` (not in spec) — the same answer for all three, so it is not an oracle. Check order: body validation 400 → seed 403 → uniqueness 409.
- A valid non-admin token → 403 `ADMIN_REQUIRED` (not in spec), checked before scope and body.
- An admin on any foreign, missing or malformed id → 403 `FORBIDDEN`; the documented 404 is unreachable.
- `/admin/users` accepts `limit` (not in spec), validates like `/users/list` and sends no `X-Total-Count` / `Link`; rows add `has_active_token` and never carry `access_token` or `last_login_ip`.
- Self-demotion is irreversible.

---

## Mail_Service — 7 operations, 95 scenarios

**Endpoints:** `POST /mail/create` · `GET /mail/{token}` · `DELETE /mail/{token}` · `GET /mail/{token}/messages` · `GET /mail/{token}/messages/{id}` · `POST /mail/{token}/send` · `POST /mail/{token}/send-to`

**Tested:** temporary mailboxes (domains, local-part rules, duplicates), sending and listing messages, cascade delete, and the SMTP response simulator with all its magic recipients.

**Features:** `MailboxCreateTests`, `MailboxGetTests`, `MailboxDeleteTests`, `MailSendTests`, `MailMessagesTests`, `MailSendToTests`

**Live findings**

- `send-to` always answers 200 — a failed delivery is data. The magic local parts (full table in `MailSendToTests.feature`) answer `accepted:false` with `smtp_code`, `enhanced_status`, `category` and no `message_id`; they match **case-insensitively on any domain, or none** (not in spec); sub-addressing breaks the match.
- An accepted `send-to` message is stored in the **sender's** mailbox and never delivered; there is no recipient validation.
- `to` missing / empty / not a string → 400 `VALIDATION_ERROR`, checked before the mailbox lookup (unknown token → 404 `MAILBOX_NOT_FOUND`).
- A magic local part cannot become a mailbox: `POST /mail/create` → 409 `RESERVED_LOCAL_PART`.

---

## File_Storage — 5 operations, 38 scenarios

**Endpoints:** `POST /files/upload` · `GET /files` · `GET /files/{id}` · `GET /files/{id}/download` · `DELETE /files/{id}`

**Tested:** token and anonymous uploads, sniffed vs declared content type, size and description boundaries, every upload rejection (400 / 413 / 415 / 422 / 401), byte-exact downloads and their headers, public metadata, "my files", ownership on delete. Every uploaded file is deleted after its scenario.

**Features:** `FileUploadTests`, `FileAccessTests`

**Live findings**

- `content_type` is **sniffed** from the bytes (Go `DetectContentType`; a leading `ff fe` is a UTF-16 BOM → `text/plain`); `declared_type` echoes the part.
- A present bad header on upload / delete → 401 — never a silent anonymous upload. Metadata and download are public and **ignore** a bad token.
- A token-owned file deleted by anyone else, or with no token → **404 `FILE_NOT_FOUND`** (not 401/403); an anonymous file can be deleted by anyone.
- HEAD on a download → 404; there is no checksum header (the scenarios compare bytes).

---

## Webhooks — 11 operations, 39 scenarios

**Endpoints:** `POST /webhooks/inbox` · `GET` + `DELETE /webhooks/{token}` · `GET /webhooks/{token}/events` · `GET /webhooks/{token}/events/{id}` · `GET` / `POST` / `PUT` / `PATCH` / `DELETE` / `HEAD /webhooks/in/{ingest_token}`

**Tested:** inbox lifecycle and counters, the two non-interchangeable tokens, capture of every method, header and query preservation, masking, binary bodies, HMAC signatures, the 64 KiB boundary, event pagination and isolation. Every inbox is deleted after its scenario.

**Features:** `WebhookInboxTests`, `WebhookCaptureTests`

**Live findings**

- Two different 429 codes: `RATE_LIMIT_EXCEEDED` (creation rate) and `TOO_MANY_INBOXES` (20 active per IP).
- Signature `t=<unix>,v1=<hmac-sha256>` has a ±300 s tolerance (not in spec); an empty signature header counts as none (`signature_valid: null`); a signature never blocks a capture.
- Events: an invalid `per_page` is silently 20 (only `page` is validated); event `query` / `body` keys are **omitted** when empty (HEAD included).
- No `success` field on any webhook 2xx. OPTIONS answers 204 and is not captured.

---

## Bug_Hunting — 7 operations, 79 scenarios

**Endpoints:** `GET /buggy` · `GET /buggy/items` · `POST /buggy/cart/total` · `GET /buggy/schedule` · `POST /bug-reports` · `GET /bug-reports` · `GET /bug-reports/{id}`

**Tested:** the intentionally buggy practice API with its wrong values pinned exactly — so a regression *or a silent fix* fails — and the auto-scored bug reports filed against it.

**Features:** `BuggyApiTests`, `BugReportTests`

**Live findings**

- The bugs are permanent and deterministic: a **full** page of `/buggy/items` drops its last item (page 1 / 10 → ids 1–9); the cart total ignores the last position (`[10×2, 5×3]` → 20.00); the schedule builds 09:00 in UTC (invisible in UTC itself).
- Bug-report score out of 100: has_steps 25 · steps_reproducible 20 · expected_actual 25 · severity_reasonable 15 · title_quality 15. Anonymous → 200 and not saved; with a token → 201, kept 24 h.
- Validation messages are cosmetically garbled — the scenarios assert codes. A present bad token → 401 before validation; another user's report → 404 `REPORT_NOT_FOUND`.

---

## Chaos_Engineering — 14 operations, 109 scenarios

**Endpoints:** `GET /chaos/cache` · `GET /chaos/delay/{seconds}` · `GET /chaos/timeout` · `GET` + `POST /chaos/echo` · `GET /chaos/flaky` · `GET /chaos/flaky/sequence` · `GET /chaos/flaky/step/{index}` · `GET /chaos/gzip` · `GET` + `POST /chaos/redirect/{n}` · `GET` + `POST /chaos/redirect/done` · `GET /chaos/status/{code}`

**Tested:** conditional requests, delays and client timeouts as asserted outcomes, request echo, seeded flakiness with a plan-driven retry loop, compression on the wire, redirect chains and method/body preservation, arbitrary status codes. Two scenarios are `@Positive` while asserting 500 / 504 — that status *is* the endpoint's behaviour ([Tag Reference](Tag-Reference#positive-with-an-error-status)).

**Features:** `ChaosCacheTests`, `ChaosTimingTests`, `ChaosEchoTests`, `ChaosFlakyTests`, `ChaosTransportTests`, `ChaosStatusTests`

**Live findings**

- `/chaos/timeout` answers 504 with a **Cloudflare page, not the documented JSON**; `/chaos/status` 502 / 504 / 52x likewise.
- `/chaos/gzip`: the encoding **follows the client's Accept-Encoding** (spec: always gzip), so the scenarios send it explicitly.
- `/chaos/redirect/{n}`: the status equals `type` (301 / 302 / 307 / 308; spec: 302), `Location` is relative, and `/done` always says `redirected: true` — it cannot detect redirects. 301/302 turn a POST into a GET in the client, 307/308 keep method and body.
- The flaky body is returned on every status (no error envelope on a rolled 4xx/5xx); the roll depends only on the seed.
- `/chaos/cache`: If-None-Match uses the weak comparison and beats If-Modified-Since; POST / HEAD are unrouted (404).

---

## Challenges — 6 operations, 39 scenarios

**Endpoints:** `GET /challenges` · `GET /challenges/progress` · `GET /challenges/{id}/hints` · `POST /challenges/{id}/hints/reveal` · `POST /challenges/{id}/start` · `POST /challenges/{id}/verify`

**Tested:** the catalog of four challenges and its filters, hints and their order, attempts (start, repeat, reset), verification rules, and each challenge solved end to end with the sandbox user's own credentials.

**Features:** `ChallengesTests`, `ChallengeFlowTests`

**Live findings**

- A malformed `attempt_id` → 409 `NO_OPEN_ATTEMPT`, not 400.
- `can_reset` appears only together with `target_missing` (a deleted sandbox).
- The locale hint for `patch-first-name` is wrong: a partial `profile` PATCH → 400 "last name is required" (the profile is validated whole).
- `start` creates a sandbox user, so it shares the create-user rate-limit bucket. Auth is checked before the id.

---

## System — 8 operations, 28 scenarios

**Endpoints:** `GET /health` · `GET /openapi.json` · `GET /openapi.yaml` · `GET /postman/collection.json` · `GET /postman/environment.json` · `GET /sse/progress` · `GET /ws/echo` · `POST /verify-recaptcha`

**Tested:** health and request-id echo; the API documents (download vs inline, contents); the Server-Sent Events progress stream; the WebSocket echo (via the `websockets` client — httpx cannot speak WebSocket); reCAPTCHA verification without a real token.

**Features:** `HealthTests`, `ApiDocsTests`, `RealtimeTests`, `RecaptchaTests`

**Live findings**

- The Postman collection has 19 variables (the spec lists 7). Documents are attachments by default, inline with `?download=false`.
- SSE bounds — `steps` 5–100, `interval_ms` 100–2000 — are not in the spec.
- WebSocket messages over 32 KiB close with 1009, but the close arrives ~20 s later — not tested. A plain GET without the handshake → 426 `UPGRADE_REQUIRED`.
- `/verify-recaptcha` has its own envelope `{success, error:<string>}`: every 400 says "Invalid request body" (the old reference said "Token is required"); a bogus token round-trips to Google → 200 `success: false`.
- HEAD `/health` is unrouted → 404.
