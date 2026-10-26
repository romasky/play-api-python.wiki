# Feature Files & Coverage

The 45 feature files under `features/play_qa_api/` are the executable specification: every status code and `error.code` the API is expected to return is written down here, and the step definitions adapt to the phrasing — never the other way round. Together they call **all 79 operations** of the Swagger spec (snapshot `docs/openapi.json`, measured by `tools/spec_coverage.py` — see [Spec Drift & Coverage](Spec-Drift-and-Coverage)). What each area tests and what the live API does differently from the spec is on [API Domains](API-Domains).

## Allure Label Hierarchy

```gherkin
@allure.label.epic:User_Lifecycle @allure.label.suite:User_Management @allure.label.subSuite:Create_User
Feature: Create User

  @Run @Smoke @Positive @allure.label.severity:critical @allure.label.story:Positive_Scenario
  Scenario: Create user with minimal required fields returns 201
    ...
```

This produces the Allure tree **Epic → Suite → SubSuite → Story**. The `@allure.label.*` tags are translated to `allure_label` markers by the `pytest_bdd_apply_tag` hook in `tests/conftest.py`; the other tags become pytest markers (`-m Smoke`). Every feature file carries an epic — `tools/check_steps.py` fails otherwise, because the CI matrix selects scenarios by epic (`--epic`). See [Tag Reference](Tag-Reference).

**Every negative scenario asserts both the HTTP status and `error.code`.** The only exceptions are responses with no error envelope: `GET /auth/basic`, HEAD/GET `/users/exists/:id`, `/verify-recaptcha` (`{success, error:<string>}`), unrouted methods (`404 text/plain "404 page not found"`) and the Cloudflare pages that replace 502/504/52x bodies.

---

## Feature File Index

Scenario counts expand Scenario Outlines to their example rows — computed with `pytest_bdd.parser.FeatureParser` and cross-checked by `tools/check_steps.py` (`799 scenarios, 4131 steps`).

### User_Lifecycle — 189 scenarios (suite `User_Management`)

| File | SubSuite | Scenarios | Covers |
|---|---|---|---|
| `CreateUserTests.feature` | Create_User | 38 | POST /users/create — minimal / all optional fields, metadata defaults, token format, username length boundaries, interests, gender / employment / theme outlines, every validation 400, `request_id` + offending field, duplicate email **and** username 409 |
| `ListUsersTests.feature` | List_Users | 13 | GET /users/list — pagination fields, per_page 5 / 100, no `access_token`, cache-control, invalid pagination outline → `400 INVALID_PAGINATION`, per_page > 100 clamped |
| `ListUsersQueryTests.feature` | List_Users_Query | 74 | `limit` vs legacy `per_page`, `X-Total-Count` and `Link` (first / prev / next / last), sort (every field, both directions, default `created_at` desc), ANDed filters isolated by a unique country, search, every 400 code and the validation order |
| `GetUserTests.feature` | Get_User | 7 | GET /users/get/:id — same id + all core fields, no password, non-existent and malformed ids → 404 |
| `OptionalAuthReadTests.feature` | Optional_Auth_Reads | 17 | Feature 17 reads — public without a header, a present malformed / unknown / revoked header → 401, token checked before the id, owner-only `metadata.last_login_ip` (admins included) |
| `UserExistsTests.feature` | User_Exists | 7 | HEAD + GET /users/exists/:id — `X-User-Exists` true / false, invalid ObjectID, false after delete |
| `OptionsTests.feature` | Options | 2 | OPTIONS /users/options — 204 and the `Allow` header |
| `UpdateUserTests.feature` | Update_User | 12 | PUT /users/update/:id — full replace, `MISSING_TOKEN` / `INVALID_TOKEN`, validation, after logout, another user's token → 403 (before body validation, also for a non-existent id), no admin override |
| `PatchUserTests.feature` | Patch_User | 10 | PATCH /users/patch/:id — single field, empty body → 200, no `access_token`, invalid email, another user's token → 403, after logout |
| `DeleteUserTests.feature` | Delete_User | 9 | DELETE /users/delete/:id — 204 with empty body, gone via GET and HEAD, no / wrong / foreign token, non-existent id with a valid token → 403 not 404 |

### Authentication — 128 scenarios (suite `Authentication`, except Token_Security)

| File | Suite / SubSuite | Scenarios | Covers |
|---|---|---|---|
| `LoginTests.feature` | Authentication / Login | 13 | POST /login — success, token format, previous token invalidated, credential and validation errors, `request_id` and `x-request-id` |
| `LogoutTests.feature` | Authentication / Logout | 9 | POST /users/logout/:id — revocation (PATCH + DELETE rejected), double logout, no header, login-logout-login flow, foreign valid token → 403 and the target's token keeps working |
| `TokenSecurityTests.feature` | **User_Management** / Token_Security | 12 | Auth hardening of PUT / PATCH / DELETE / logout — empty `Bearer `, logged-out attacker vs another account, malformed header outline, user B's valid token vs user A → 403. See [Authorization Header Testing](Authorization-Header-Testing) |
| `BasicAuthTests.feature` | Authentication / Basic_Auth | 6 | GET /auth/basic — admin/admin 200, no header (+ `WWW-Authenticate`), wrong password, malformed header outline |
| `JwtLoginTests.feature` | Authentication / JWT_Login | 13 | POST /jwt/login — token pair and lifetimes, `access_ttl_seconds`, opaque token not rotated, schemes do not mix, validation 400, `INVALID_CREDENTIALS`, 413 over 16 KiB |
| `JwtMeTests.feature` | Authentication / JWT_Me | 21 | GET /jwt/me — claims, `MISSING_TOKEN`, malformed header and non-JWT values → `INVALID_TOKEN_FORMAT`, forged tokens → `INVALID_SIGNATURE`, `TOKEN_EXPIRED`, refresh token → `WRONG_TOKEN_TYPE` |
| `JwtRefreshTests.feature` | Authentication / JWT_Refresh | 17 | POST /jwt/refresh — new access token only, reusable refresh token, wrong type / expired / forged / malformed, body validation, Authorization header ignored, 413 |
| `JwtDecodeTests.feature` | Authentication / JWT_Decode | 19 | POST /jwt/decode — genuine, expired and forged tokens reported (not rejected), nullable keys always present, non-JWT → `400 INVALID_JWT_FORMAT`, body validation, 413 |
| `StoreLoginTests.feature` | Authentication / Store_Login | 18 | POST /store/login — SauceDemo personas and behaviour flags, `performance_glitch_user` delay, `USER_LOCKED_OUT` only after the right password, case / whitespace sensitivity, validation |

> `TokenSecurityTests` carries suite `User_Management` for historical reasons (it used to inherit a label-based pacing sleep, which no longer exists — see [Rate Limiting & Pacing](Rate-Limiting-and-Pacing)).

### Chaos_Engineering — 109 scenarios (suite `Chaos_Engineering`)

| File | SubSuite | Scenarios | Covers |
|---|---|---|---|
| `ChaosCacheTests.feature` | Chaos_Cache | 12 | GET /chaos/cache — ETag / Last-Modified validators, If-None-Match (weak, list, `*`) → 304, If-Modified-Since, INM beats IMS, POST / HEAD unrouted → 404 |
| `ChaosTimingTests.feature` | Chaos_Timing | 14 | /chaos/delay and /chaos/timeout — hold times, `INVALID_DELAY` / `INVALID_TIMEOUT`, client read timeouts as asserted outcomes, 504 as a Cloudflare page |
| `ChaosEchoTests.feature` | Chaos_Echo | 13 | GET / POST /chaos/echo — method, path, query, masked headers, `X-Request-ID` propagation, JSON / text / binary bodies, 64 KiB truncation, 413 over 1 MiB |
| `ChaosFlakyTests.feature` | Chaos_Flaky | 29 | /chaos/flaky, /flaky/sequence, /flaky/step/{i} — seeded reproducibility, fail_rate 0 / 1, custom fail_status, the stable seed-20 plan, a retry loop over the plan, every 400 code |
| `ChaosTransportTests.feature` | Chaos_Transport | 23 | /chaos/gzip (encoding follows Accept-Encoding, magic bytes on the wire) and /chaos/redirect/{n} — hop types 301/302/307/308, relative Location, 10-hop chain, POST body kept or dropped, /done, 400 codes |
| `ChaosStatusTests.feature` | Chaos_Status | 18 | GET /chaos/status/{code} — status + message, bodyless 204/205/304, 3xx without Location, Cloudflare-replaced 502/504/52x, `INVALID_STATUS_CODE` |

### Mail_Service — 95 scenarios (suite `Mail_Service`)

| File | SubSuite | Scenarios | Covers |
|---|---|---|---|
| `MailboxCreateTests.feature` | Mailbox_Create | 18 | POST /mail/create — empty body, custom local_part, all domains, length boundaries, `_` and `-`, validation 400s, duplicate address 409, UUID token |
| `MailboxGetTests.feature` | Mailbox_Get | 3 | GET /mail/:token — required fields, non-existent token 404 |
| `MailboxDeleteTests.feature` | Mailbox_Delete | 8 | DELETE /mail/:token — 204 with empty body, gone afterwards, double delete 404, messages cascade-deleted |
| `MailSendTests.feature` | Mail_Send | 7 | POST /mail/:token/send — success, html_body, the three required-field errors, non-existent mailbox |
| `MailMessagesTests.feature` | Mail_Messages | 8 | GET /mail/:token/messages(/:id) — count, list has `body_preview` but no full body, newest first, wrong mailbox / fake id → `MESSAGE_NOT_FOUND` |
| `MailSendToTests.feature` | Mail_Send_To | 51 | POST /mail/:token/send-to (SMTP simulator) — the magic recipients and their SMTP codes, case / domain-insensitive matching, sub-addressing, normal recipients stored in the sender's mailbox, validation before lookup, `RESERVED_LOCAL_PART` |

### Bug_Hunting — 79 scenarios (suite `Bug_Hunting`)

| File | SubSuite | Scenarios | Covers |
|---|---|---|---|
| `BuggyApiTests.feature` | Buggy_API | 44 | /buggy catalog, /buggy/items (a full page drops its last item), /buggy/cart/total (ignores the last position), /buggy/schedule (09:00 built in UTC) — the wrong values pinned exactly, plus validation |
| `BugReportTests.feature` | Bug_Reports | 35 | POST / GET /bug-reports — scoring on the five criteria, anonymous 200 vs saved 201, owner-only reads, `UNKNOWN_BUG_ID`, `VALIDATION_ERROR`, 413, a bad token → 401 before validation, `REPORT_NOT_FOUND` |

### Administration — 55 scenarios (suite `Administration`)

| File | SubSuite | Scenarios | Covers |
|---|---|---|---|
| `CreateAdminTests.feature` | Create_Admin | 12 | POST /users/create-admin — published seed → 201 role admin, public create ignores `role`, wrong / empty / absent seed → `INVALID_SEED_CODE`, check order 400 → 403 → 409 |
| `AdminTests.feature` | Admin_Endpoints | 43 | /admin/stats, /admin/users, role, delete — auth matrix (401s, `ADMIN_REQUIRED`), `has_active_token`, list queries and validation, own-account scope (`FORBIDDEN` for any other id), irreversible self-demotion, self-delete, re-login keeps the role |

### Challenges — 39 scenarios (suite `Challenges`)

| File | SubSuite | Scenarios | Covers |
|---|---|---|---|
| `ChallengesTests.feature` | Challenge_Catalog | 33 | Catalog and filters, public hint metadata, auth before id, progress, start / repeat start / reset, `NO_OPEN_ATTEMPT`, hints revealed in order, every 400 / 404 / 409 |
| `ChallengeFlowTests.feature` | Challenge_Solving | 6 | Each of the four challenges solved end to end, hints free of charge, the wrong locale hint, resetting a missing sandbox |

### Webhooks — 39 scenarios (suite `Webhooks`)

| File | SubSuite | Scenarios | Covers |
|---|---|---|---|
| `WebhookInboxTests.feature` | Webhook_Inbox | 16 | Create / read / delete an inbox, signing secret never returned, counters, events newest first and paginated, `per_page` silently defaulted, `page` validated, private vs ingest token not interchangeable |
| `WebhookCaptureTests.feature` | Webhook_Capture | 23 | ANY /webhooks/in/{ingest_token} — every method, HEAD / OPTIONS, repeated headers and query keys, masked secrets, base64 binary, HMAC signature true / false / null, 64 KiB boundary, unknown tokens and events, isolation per inbox |

### File_Storage — 38 scenarios (suite `File_Storage`)

| File | SubSuite | Scenarios | Covers |
|---|---|---|---|
| `FileUploadTests.feature` | File_Upload | 20 | POST /files/upload — with / without a token, sniffed vs declared type, description and 5 MiB boundaries, `INVALID_MULTIPART`, `NO_FILE`, `EMPTY_FILE`, 415, 422, 413, a bad header → 401 (never an anonymous upload) |
| `FileAccessTests.feature` | File_Access | 18 | Byte-exact download and its headers, inline vs attachment, RFC 5987 filenames, public metadata, my files, owner-only delete (others get 404), anonymous files deletable by anyone, validation and 404s |

### System — 28 scenarios (four suites)

| File | Suite / SubSuite | Scenarios | Covers |
|---|---|---|---|
| `HealthTests.feature` | Health_Check / Availability | 4 | GET /health — `status == ok`, content type, generated and echoed `X-Request-ID` |
| `ApiDocsTests.feature` | API_Discovery / API_Documents | 9 | OpenAPI JSON / YAML and Postman collection / environment — attachment by default, inline with `download=false`, document contents |
| `RealtimeTests.feature` | Realtime / SSE_and_WebSocket | 10 | GET /sse/progress (events to 100 %, uncached stream, bounds) and /ws/echo (welcome, text and binary echo, plain GET → 426) |
| `RecaptchaTests.feature` | Recaptcha / Verify_Recaptcha | 5 | POST /verify-recaptcha — 400 "Invalid request body" variants, a bogus token → 200 `success:false` |

---

## Totals

| Epic | Files | Scenarios |
|---|---|---|
| User_Lifecycle | 10 | 189 |
| Authentication | 9 | 128 |
| Chaos_Engineering | 6 | 109 |
| Mail_Service | 6 | 95 |
| Bug_Hunting | 2 | 79 |
| Administration | 2 | 55 |
| Challenges | 2 | 39 |
| Webhooks | 2 | 39 |
| File_Storage | 2 | 38 |
| System | 4 | 28 |
| **Total** | **45** | **799** |

By type: 345 `@Positive`, 428 `@Negative`, 26 `@Flow`; 92 of them also `@Smoke`. No scenario currently carries `@Ignore`, `@Bug` or `@NotImplemented`.

---

## Running a Subset

```bash
uv run pytest -m Smoke                              # marker (92 scenarios)
uv run pytest -m "Negative and Run"                 # marker expression
uv run pytest --epic Webhooks --epic File_Storage   # one or more Allure epics (what the CI matrix does)
uv run pytest -k "empty_bearer or malformed_authorization"   # test-id substring (snake_case scenario names)
```

Feature-file paths are not selectable (all scenarios are bound by one `scenarios("play_qa_api")` call); select an area with `--epic`, a sub-suite with `-k` on scenario names.
