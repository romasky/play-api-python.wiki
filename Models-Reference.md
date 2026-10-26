# Models Reference

Models live in `src/play_api/models/`, in three parts:

| Part | File | What it is |
|---|---|---|
| **Request models** | `requests.py` | pydantic builders for what you send |
| **Factories** | `factories.py` | ready-made bodies for scenarios (valid ones, bodies assembled from context keys, named invalid variants) |
| **Response contracts** | `responses/` (one module per API domain) | pydantic shapes for what comes back, a 2xx contract registry, and domain assertion helpers |

Steps never build JSON by hand: they pick a body from `factories` (or a request model), hand it to a service in `play_api.services`, and assert through a contract or helper. The only exception is the `… with raw body "{…}"` steps (deliberately broken payloads — see [Step Definitions Reference](Step-Definitions-Reference#raw-bodies-and-quote-escaping)).

---

## Request models — `requests.py`

Every builder inherits from `Body`:

```python
class Body(BaseModel):
    model_config = ConfigDict(populate_by_name=True, extra="forbid")

    def to_body(self) -> dict[str, Any]:
        return self.model_dump(by_alias=True, exclude_none=True)
```

- **`exclude_none=True`** — unset optional fields are simply *absent* from the JSON, never `null` (the Python equivalent of the JS port's `JSON.parse(JSON.stringify(obj))`). `ProfileReq(first_name="John")` serializes to `{"first_name": "John"}`.
- **`extra="forbid"`** — a misspelled field name fails at build time instead of being sent silently.
- **`by_alias=True` + `populate_by_name=True`** — field names are already the API's snake_case keys; the one alias is `SendMessageReq.from_` → `"from"` (a Python keyword).
- You rarely call `to_body()` yourself: `client.request()` serialises any `Body` passed as `json=`.

| Model | Fields (required in **bold**) | Used by |
|---|---|---|
| `CreateUserReq` | `email`, `username`, `password`, `profile: ProfileReq`, `contacts: ContactsReq`, `address: AddressReq`, `employment: EmploymentReq`, `settings: SettingsReq` (all optional) | POST `/users/create`, PUT `/users/update/:id` (no password), PATCH `/users/patch/:id` (any subset) |
| `CreateAdminReq` | `CreateUserReq` + `seed_code` | POST `/users/create-admin` |
| `ProfileReq` | `first_name`, `last_name`, `middle_name`, `gender`, `bio`, `date_of_birth`, `interests: list[str]`, `avatar_url` | |
| `ContactsReq` | `phone`, `telegram`, `whatsapp`, `linkedin`, `github`, `website` | |
| `AddressReq` | `country`, `state`, `city`, `street`, `building`, `apartment`, `zip_code`, `coordinates: Coordinates(latitude, longitude)` | |
| `EmploymentReq` | `status`, `company`, `position`, `department`, `start_date`, `salary: Salary(amount, currency)` | |
| `SettingsReq` | `language`, `timezone`, `theme`, `notifications_enabled`, `two_factor_enabled`, `private_profile` | |
| `SetRoleReq` | **`role`** | PATCH `/admin/users/:id/role` |
| `LoginReq` | **`email`**, **`password`** | POST `/login` |
| `JwtLoginReq` | **`email`**, **`password`**, `access_ttl_seconds` (1..900) | POST `/jwt/login` |
| `JwtRefreshReq` | **`refresh_token`** | POST `/jwt/refresh` |
| `JwtDecodeReq` | **`token`** | POST `/jwt/decode` |
| `StoreLoginReq` | **`username`**, **`password`** | POST `/store/login` |
| `RevealHintReq` | **`level`** (1..3, in order) | POST `/challenges/:id/hints/reveal` |
| `CartReq` | **`items: list[CartItem(price, qty)]`** | POST `/buggy/cart/total` |
| `CreateMailboxReq` | `domain`, `local_part` | POST `/mail/create` |
| `SendMessageReq` | **`from_`** (alias `from`), **`subject`**, **`body`** | POST `/mail/:token/send` |
| `SendToReq` | **`to`**, `subject`, `body` | POST `/mail/:token/send-to` |

```python
from play_api.models.requests import CreateMailboxReq, SendMessageReq

CreateMailboxReq().to_body()                       # → {}
CreateMailboxReq(local_part="mytestbox").to_body() # → {"local_part": "mytestbox"}
SendMessageReq(from_="a@example.com", subject="Hi", body="Text").to_body()
# → {"from": "a@example.com", "subject": "Hi", "body": "Text"}
```

### Raw bodies

`… with raw body "{…}"` steps bypass the models on purpose (missing fields, wrong types, truncated JSON). The argument goes through `ctx.render()` (`${key}` placeholders) and `utils.gherkin.raw_json()`, which undoes the Gherkin quote escaping and parses the JSON. Text that does not parse, and the literal `null`, come back as `RawJson` (`play_api.api.client`) and are sent byte-for-byte as `application/json`.

---

## Factories — `factories.py`

| Function | Returns |
|---|---|
| `minimal_profile()` | `ProfileReq` with a generated first and last name |
| `minimal_user(country=None)` | valid `CreateUserReq`: generated email / username / password + minimal profile; `country` sets `address.country` to isolate the user in shared `/users/list` queries (`filter=address.country:…`) |
| `admin(seed_code=settings.admin_seed_code, email=None)` | valid `CreateAdminReq` with the configured seed code (`ADMIN_SEED_CODE`, default `play-qa-admin`); `seed_code=None` omits the field; `email` overrides the generated one |
| `user_from_context(ctx, *, with_password=True)` | `CreateUserReq` assembled from context keys set by earlier steps (below) |
| `random_update()` | valid PUT body (email, username, minimal profile — no password) |
| `random_patch()` | PATCH body with a random `username` |
| `user_with_all_optional_fields()` | every optional section filled with fixed sample values (+ generated email / username / password / names / phones) |
| `perfect_bug_report(bug_id="cart-total-wrong", severity=None)` | a bug-report dict that scores 100 for a catalogued bug |
| `bug_report(variant)` | a named variant of the perfect `cart-total-wrong` report |
| `cart(spec)` | `CartReq` from `"10x2, 5.50x3"` (price × qty per position) |
| `cart_of(count)` | `CartReq` with `count` positions of price 1 × qty 1 |

### `user_from_context`

Used by `Create user with body / with full body` and `Update user … with token …`. It reads:

| Context key | Body field | Lookup |
|---|---|---|
| `email`, `username`, `password` | top-level | `ctx.str` (passthrough — an unset key would send its own name) |
| `firstName`, `lastName` | `profile.first_name / last_name` | `ctx.str` |
| `gender`, `profileBio`, `dateOfBirth`, `interests`, `avatarUrl` | `profile.*` | `ctx.opt` — absent if never set |
| `contacts`, `address`, `employment`, `settings` | sub-objects (dicts saved by `Set employment status …`, `Set theme …`) | `ctx.opt`, wrapped in the matching model |

`with_password=False` (the PUT step) leaves `password` out.

### Bug reports

A report scores 100 when it has ≥ 2 steps, one step names the bug's METHOD + path, `expected` / `actual` are ≥ 10 chars and differ, the severity is in the bug's allowed set, and the title is ≥ 12 chars. `perfect_bug_report` knows three catalogued bugs (`pagination-off-by-one` → GET `/buggy/items`, `low`; `cart-total-wrong` → POST `/buggy/cart/total`, `high`; `timezone-shift` → GET `/buggy/schedule`, `medium`); any other id falls back to GET `/buggy`, `medium`.

`bug_report(variant)` names: `zero score`, `lowercase method in steps`, `missing bug_id`, `bug_id 65 chars`, `missing severity`, `blocker severity`, `capitalised severity`, `blank title`, `title 201 chars`, `expected 2001 chars`, `no steps`, `21 steps`, `a blank step`, `oversized body`. An unknown name fails with the list of valid ones (`utils.lookup.choose`).

---

## Response contracts — `models/responses/`

### `Contract` base (`responses/base.py`)

```python
class Contract(BaseModel):
    # strict: an int field rejects "900", a bool rejects "true" / 1 (an int still satisfies a float field)
    model_config = ConfigDict(extra="allow", strict=True)

    @classmethod
    def check(cls, body: Any) -> Self:
        try:
            return cls.model_validate(body)
        except ValidationError as exc:
            raise AssertionError(f"{cls.__name__} contract violated:\n{exc}\nBody: {body}") from None
```

Rules every contract follows:

- **`strict=True`** — no type coercion: a number sent as a string, or `1` for a boolean, is a violation.
- **`extra="allow"`** — the API may add fields; a contract lists only the documented, always-present ones.
- **Optional fields** are `X | None = None` (may be missing).
- **Always-present but nullable fields** are `X | None = Field(...)` — required, so a *missing* key is a violation while `null` is accepted (e.g. `JwtDecodeResponse.signature_valid / expired / expires_at / issued_at`, `EventSummary.signature_valid`, `EchoResponse.body / raw_body`, `FlakyResponse.seed`).
- pydantic reports every missing / invalid field in one message.

### Shared error envelope (`base.py`)

| Contract | Fields |
|---|---|
| `ErrorEnvelope` | `success: bool`, `error: ErrorDetails(code, message?, details?)`, `request_id?` |

Not used by `GET /auth/basic` (`{error, message}`), Cloudflare 52x pages, `/chaos/flaky` failures, or `/verify-recaptcha` — assert those field by field.

### Contracts per module

| Module | Contracts |
|---|---|
| `system.py` | `HealthResponse`, `OpenApiDocument`, `PostmanCollection`, `PostmanEnvironment`, `RecaptchaVerifyResponse` |
| `users.py` | `UserResponse` (`id`, `email`, `username`, `profile`, `metadata`), `UsersListResponse` (`users`, `page`, `per_page`, `total`, `total_pages`), `LogoutResponse` |
| `auth.py` | `LoginResponse`, `BasicAuthResponse`, `JwtLoginResponse`, `JwtRefreshResponse`, `JwtMeResponse`, `JwtDecodeResponse`, `StoreLoginResponse` (+ `StoreBehavior`) |
| `admin.py` | `AdminStatsResponse` (+ `RoleCounts`), `AdminUsersListResponse` (same envelope as `UsersListResponse`) |
| `mail.py` | `MailboxResponse`, `MessagesListResponse`, `MessageResponse` (`from_` alias `from`), `SendToResponse` |
| `files.py` | `FileItem`, `FileUploadResponse`, `FileMetadataResponse`, `FilesListResponse` |
| `webhooks.py` | `WebhookInbox`, `WebhookInboxCreated` (+ `signing_secret`, 201 only), `IngestAccepted`, `EventSummary`, `EventsListResponse`, `WebhookEvent` |
| `bug_reports.py` | `ScoreFeedback`, `Score`, `BugReportSubmitted`, `BugReportsList`, `BugReportDetail` |
| `buggy.py` | `BugEntry`, `BuggyCatalogResponse`, `BuggyItem`, `BuggyItemsResponse`, `CartTotalResponse`, `ScheduleResponse` |
| `challenges.py` | `Challenge`, `ChallengesResponse`, `ProgressResponse`, `HintLevel`, `HintsResponse`, `RevealResponse`, `StartResponse`, `VerifyResponse` |
| `chaos.py` | `CacheResponse`, `DelayResponse`, `EchoResponse`, `FlakyResponse`, `FlakyStep`, `FlakySequenceResponse`, `FlakyStepResponse`, `GzipResponse`, `RedirectDoneResponse`, `StatusResponse` |

The field lists are in the source; each class docstring notes the quirks (no `success` on webhook bodies, anonymous bug reports without `report_id`, the three shapes of a challenge `start`, …).

### Every 2xx response is contract-checked automatically

Each domain module ends with a `CONTRACTS_2XX` tuple of `entry(method, path_regex, Contract)` rows (the regex is anchored as `/api/v1<path>$`). `responses/__init__.py` concatenates them into one registry — **64 rows** today — and exposes:

```python
def contract_for(method: str, path: str) -> type[Contract] | None:
    """The documented 2xx contract for an endpoint, or None if it has none (empty-body responses)."""
    return next((c for m, rx, c in _CONTRACTS_2XX if m == method and rx.search(path)), None)
```

`client.request()` calls it for every response with a 2xx status and a JSON body, and runs `contract.check(body)` inside a nested Allure step `Contract: <Name>`. A field disappearing from `POST /mail/create` therefore fails the request step even in a scenario that only asserts the status code. Endpoints answering 2xx with an empty body (DELETE 204, HEAD, OPTIONS, 304) or raw bytes (file downloads, `openapi.yaml`) have no row.

**`ContractViolation`** (`play_api.api.client`, a subclass of `AssertionError`) is what the client raises. It carries the real `response`, so a create step can still register its cleanup: `tests/steps/support.save_created()` catches it, defers the deletion when the status was 201, and re-raises — a leaked webhook inbox or upload would otherwise count against a per-IP quota.

**Adding an endpoint:** add its contract to the domain module **and** a row to that module's `CONTRACTS_2XX`.

### Domain assertion helpers

Imported by step modules from the domain module:

| Helper | Module | Checks |
|---|---|---|
| `assert_error_code(body, code)` | `base` | `ErrorEnvelope` + `error.code == code` |
| `assert_has_request_id(body)` | `base` | `ErrorEnvelope` with a non-empty `request_id` |
| `assert_login_successful(body)` | `auth` | `LoginResponse` + `success is True` |
| `assert_admin_stats_consistent(body)` | `admin` | `by_role` sums to `total`; `0 ≤ with_active_token ≤ total`; `by_role.admin ≥ 1` |
| `assert_messages_have_no_full_body(body)` | `mail` | every `messages[]` item has `body_preview` and none has `body` / `html_body` / `headers` |
| `assert_criterion(body, criterion, ok)` | `bug_reports` | the feedback item for `criterion` has that `ok` |
| `assert_every_criterion(body, ok)` | `bug_reports` | 5 feedback items, all with that `ok`; failed ones carry `params`, passed ones do not |
| `assert_item_ids(body, ids)` | `buggy` | `BuggyItemsResponse` item ids equal `ids` |
| `assert_prices_follow_ids(body)` | `buggy` | every price equals id × 1.25 (Decimal) |
| `assert_cart_total(raw_text, expected)` | `buggy` | `total` parsed from the raw text with `Decimal` equals `expected` (exact cents) |

`UserResponse.check(body)` and `UsersListResponse.check(body)` are also called directly by steps. Generic, contract-free checks (lists, sorting, `Link` header, pagination, SSE, JWT claims, Cloudflare pages) live in `play_api/assertions.py`.

---

## `utils/json_path.py`

Not a model, but the foundation of every generic body check:

```python
get_path(body, "metadata.role")       # 'user' | None — never raises
get_path(body, "messages.0.subject")  # list index segments work
has_path(body, "profile.bio")         # True only if every segment is a real key / index
has_path(body, "access_token")        # False → genuinely absent, not merely null
```
