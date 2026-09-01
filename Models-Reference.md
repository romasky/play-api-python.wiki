# Models Reference

Models live in `src/play_api/models/`. They are split into **request builders** (`requests.py` — what you send) and **response contracts** (`responses.py` — what you assert on what comes back). Both are pydantic 2 models.

---

## Request Models — `requests.py`

All builders inherit from `_Body`:

```python
class _Body(BaseModel):
    model_config = ConfigDict(populate_by_name=True, extra="forbid")

    def to_body(self) -> dict[str, Any]:
        return self.model_dump(by_alias=True, exclude_none=True)
```

**Key behavior:** `exclude_none=True` strips unset optional fields. `ProfileReq(first_name="John")` serializes to `{"first_name": "John"}` — nothing else is sent. This is the equivalent of JS's `JSON.parse(JSON.stringify(obj))` and Java's `@JsonInclude(NON_NULL)`. Field names are already the API's snake_case keys, so no alias mapping is needed (except `from`).

### `CreateUserReq`

Used for POST `/users/create`, PUT `/users/update/:id` (no password) and PATCH `/users/patch/:id` (any subset).

```python
from play_api.models.requests import CreateUserReq, ProfileReq, ContactsReq, AddressReq, EmploymentReq, SettingsReq

# Minimal — only required fields
body = CreateUserReq(
    email="user@example.com", username="johndoe", password="Pass_secret123!1",
    profile=ProfileReq(first_name="John", last_name="Doe"),
).to_body()

# Full — with all optional sub-models
body = CreateUserReq(
    email=email, username=username, password=password,
    profile=ProfileReq(first_name=..., last_name=..., gender="male", bio="QA engineer", interests=["coding"]),
    contacts=ContactsReq(phone="+12345678901", telegram="@john"),
    address=AddressReq(country="US", city="San Francisco", zip_code="94105",
                       coordinates={"latitude": 37.7749, "longitude": -122.4194}),
    employment=EmploymentReq(status="employed", company="Acme", position="QA Lead",
                             salary={"amount": 120000, "currency": "USD"}),
    settings=SettingsReq(language="en", theme="dark", notifications_enabled=True),
).to_body()
```

Sub-models: `ProfileReq` (`first_name`, `last_name`, `middle_name`, `gender`, `bio`, `date_of_birth`, `interests`, `avatar_url`), `ContactsReq`, `AddressReq` (+ `Coordinates`), `EmploymentReq` (+ `Salary`), `SettingsReq`. `extra="forbid"` means a typo in a field name fails loudly at build time instead of being silently sent.

### `LoginReq`

```python
LoginReq(email="user@example.com", password="Pass_secret123!1").to_body()
# → {"email": "...", "password": "..."}
```

### `CreateMailboxReq`

```python
CreateMailboxReq().to_body()                          # → {}
CreateMailboxReq(domain="temp.play-qa.com").to_body() # → {"domain": "temp.play-qa.com"}
CreateMailboxReq(local_part="mytestbox").to_body()    # → {"local_part": "mytestbox"}
```

### `SendMessageReq`

`from` is a Python keyword, so the field is `from_` with `Field(alias="from")`; build it with the alias:

```python
SendMessageReq(**{"from": "sender@example.com"}, subject="Hello", body="Plain text",
               html_body="<p>HTML</p>").to_body()      # html_body optional
# → {"from": "...", "subject": "...", "body": "...", "html_body": "..."}
```

### Raw bodies

`… with raw body "{…}"` steps bypass the builders on purpose (missing required fields, wrong types). Their argument goes through `play_api.utils.gherkin.raw_json()`, which undoes the Gherkin `\"` escaping before `json.loads`.

---

## Response Contracts — `responses.py`

Contracts inherit from `_Contract` (`extra="allow"` — the API may add fields; the contract asserts the documented ones):

```python
class _Contract(BaseModel):
    model_config = ConfigDict(extra="allow")

    @classmethod
    def check(cls, body):
        try:
            return cls.model_validate(body)
        except ValidationError as exc:
            raise AssertionError(f"{cls.__name__} contract violated:\n{exc}\nBody: {body}") from None
```

| Contract | Required fields |
|---|---|
| `ErrorEnvelope` | `success: bool`, `error: ErrorDetails(code, message?, details?)`, `request_id?` |
| `UserResponse` | `id`, `email`, `username`, `profile: dict`, `metadata: dict` |
| `LoginResponse` | `success`, `access_token`, `user_id`, `email`, `username`, `expires_at` |
| `UsersListResponse` | `users: list[dict]`, `page`, `per_page`, `total_pages` |
| `MessagesListResponse` | `messages: list[dict]`, `count` |

### Assertion helpers used by steps

```python
assert_error_code(body, "VALIDATION_ERROR")          # ErrorEnvelope + error.code equality
assert_has_request_id(body)                          # non-empty request_id
assert_login_successful(body)                        # LoginResponse + success is True
assert_user_core_fields(body)                        # UserResponse
assert_list_items_have_no_field(body, "access_token")# no users[] item has the (dotted) field
assert_messages_have_no_full_body(body)              # every message has body_preview, none has body/html_body/headers
```

> `GET /auth/basic` does **not** use the standard envelope (`{ "error": "Unauthorized", "message": … }`) — assert its fields with the generic `Assert field … equals …` step.

### Every 2xx response is contract-checked automatically

`responses.py` also declares contracts for the remaining documented 2xx shapes — `HealthResponse`, `BasicAuthResponse`, `LogoutResponse`, `MailboxResponse`, `MessageResponse` — and a registry mapping endpoints to them:

```python
_CONTRACTS_2XX = (
    ("GET",  re.compile(r"/api/v1/health$"),                    HealthResponse),
    ("POST", re.compile(r"/api/v1/users/create$"),              UserResponse),
    ("GET",  re.compile(r"/api/v1/mail/[^/]+/messages/[^/]+$"), MessageResponse),
    …
)

def contract_for(method: str, path: str) -> type[_Contract] | None: ...
```

`client.request()` calls `contract_for(method, path)` for every 2xx JSON response and runs `contract.check(body)` inside a nested Allure step `Contract: <Name>`. A field disappearing from `POST /mail/create` therefore fails the request step even in a scenario that only asserts the status code. Endpoints answering with an empty body (DELETE 204, HEAD/GET exists, OPTIONS) have no entry.

This is the main upgrade over the JS port: pydantic reports *every* missing/invalid field in one message, and the schema of each endpoint is verified 181 times per run instead of only where a step asks for it.

---

## `utils/json_path.py`

Not a model, but the foundation of every generic body check:

```python
get_path(body, "metadata.role")       # 'user' | None — never raises
get_path(body, "messages.0.subject")  # list index segments work
has_path(body, "profile.bio")         # True only if every segment is a real key / index
has_path(body, "access_token")        # False → genuinely absent, not merely null
```
