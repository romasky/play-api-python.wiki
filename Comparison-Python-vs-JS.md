# Comparison: Python vs JS vs Java

This page documents the key differences between **play-api-python** (this project), [play-api-js](https://github.com/romasky/play-api-js) and [play-api-java](https://github.com/romasky/play-api-java). All three run the same Gherkin scenario set.

---

## Stack Mapping

| Java | JavaScript | Python | Notes |
|---|---|---|---|
| Maven | npm / package.json | **uv** / `pyproject.toml` + `uv.lock` | Dependency management |
| JUnit 5 Platform Suite | `@cucumber/cucumber` CLI | **pytest** | Test runner |
| Cucumber 7 (`cucumber-java`) | `@cucumber/cucumber` ^10 | **pytest-bdd 8.1** (`gherkin-official` parser) | BDD engine |
| Rest Assured 5 | `axios` ^1.6 | **httpx** (`httpx2` 2.12) | HTTP client |
| Jackson (`ObjectMapper`) | `JSON.parse / JSON.stringify` | **pydantic 2** | Serialization |
| Lombok `@Builder @Data` | Factory functions | pydantic request models + `to_body()` | Request builders |
| `@JsonInclude(NON_NULL)` | `JSON.parse(JSON.stringify(obj))` | `model_dump(exclude_none=True)` | Omit unset fields |
| Typed DTOs + `Convert … to X` steps | `utils/jsonPath` + generic `Assert field …` | `utils/json_path` **and** pydantic response contracts | Response checks |
| Allure Cucumber7 JVM | `allure-cucumberjs` ^3 | **`allure-pytest-bdd` 2.16** | Results adapter |
| AspectJ `@Step` | `step()` + awaited `attachment()` | `allure.step()` + `allure.attach()` (sync) | One sub-step per HTTP call |
| PropertyHandler | `dotenv` + `process.env` | **pydantic-settings** | Config loading |
| `mvn allure:report` | `allure generate` (npm, Allure 3) | same `npx allure@3` CLI | Report generation |
| `ScenarioContext.java` (static maps) | `scenarioContext.js` (module singleton) | `ScenarioContext` **fixture** over a session dict | Shared state |
| Cucumber `Before` hooks | Cucumber `Before` hooks | autouse pytest **fixture** reading `allure_label` markers | Rate-limit pacing |

---

## Key Behavioral Differences

### Step matching is keyword-typed
Cucumber (Java and JS) ignores `Given/When/Then`. pytest-bdd matches by keyword, with `And`/`But` inheriting the previous one. Steps that the features use after more than one keyword (`Extract`, `Generate …`, `Save …`, `Get and check status code`) are registered with the keyword-agnostic `@step`; everything else uses its natural decorator. `tools/check_steps.py` verifies the result offline.

### Step arguments arrive verbatim
Cucumber's `{string}` type unescapes `\"`; pytest-bdd's `parsers.parse` does not, so `… with raw body "{\"email\":…}"` goes through `utils/gherkin.raw_json()`. Also `parse`'s `{}` needs at least one character, so `Set interests ""` uses a `parsers.re` pattern.

### Raw Authorization headers
axios trims surrounding whitespace from header values, so JS sent `"Bearer"` for `"Bearer "`. httpx's h11 layer *refuses* such a value (`LocalProtocolError`). `client.request()` trims before sending to reproduce the JS wire behaviour; the outcome (`INVALID_TOKEN_FORMAT`) is identical.

### Response contracts are typed — and applied to every 2xx
The JS `*Response.js` modules check field presence by hand, only where a step asks. Python declares every documented 2xx shape as a pydantic model (`UserResponse`, `LoginResponse`, `UsersListResponse`, `MailboxResponse`, `MessageResponse`, `MessagesListResponse`, `LogoutResponse`, `HealthResponse`, `BasicAuthResponse`, plus `ErrorEnvelope`) and `client.request()` validates each 2xx JSON body against the matching contract automatically; one `check()` reports every violation at once.

### Test data
JS uses hand-rolled random strings everywhere. Python uses **Faker** for human-looking, non-unique data (names, message subject/body, sender local part) and keeps random alphanumerics where the API needs uniqueness (`email`, `username`, mailbox `local_part`) or an exact shape (`password`, phone, fake ids).

### Static analysis
JS has no lint/type gate. Python runs `ruff` (lint + format) and `mypy --strict` in CI before the tests.

### No `Before` hook for context
JS needed `Before(scenario → ctx.setScenario(scenario))` to key its local store. The Python context is a function-scoped fixture — a fresh local store per scenario for free.

### Allure per-step parameters
allure-js-commons has `ctx.parameter()`; allure-python does not. `path`/`headers`/`status` are small attachments inside the HTTP sub-step instead. `allure.attach` is synchronous, so the JS "attachment after step closed" race cannot happen.

### Selecting tests
Cucumber selects by feature path, tag expression or `--name`. pytest selects by marker (`-m Smoke`) or test-id substring (`-k empty_bearer`); feature-file paths are not selectable because all scenarios are bound by one `scenarios("play_qa_api")` call.

### HTTP Error Handling
Rest Assured never throws on HTTP errors; axios throws by default and JS sets `validateStatus: () => true`; httpx never raises on status codes out of the box — nothing to configure.

### Timeout unit
`REQUEST_TIMEOUT` is milliseconds in JS (`20000`) and **seconds** in Python (`20`).

---

## Test Count

| | Java | JavaScript | Python |
|---|---|---|---|
| Feature files | 17 | 18 | 18 (identical to JS) |
| Scenarios (outlines expanded) | ~147 | 181 | 181 |
| Endpoints covered | 18 | 19 | 19 |
| Step definitions | — | 97 | 94 (JS's three unused OPTIONS asserts dropped; the 15 generators are explicit functions) |
| Full run | — | ≈ 10 min | ≈ 8 min 16 s |

---

## What Was Intentionally Preserved

1. **Gherkin scenario set** — byte-identical feature files, same expected `error.code`s
2. **`_g` / `_l` context scoping** — same convention, same passthrough behavior
3. **Rate-limit pacing** as pre-emptive sleeps, not retries; `TokenSecurityTests` under suite `User_Management` for the 2 s pacing
4. **Allure label hierarchy** — same Epic/Suite/SubSuite/Story structure, same `categories.json`
5. **Single-threaded execution** — no `pytest-xdist`
6. **`bearer_header()` helper** — prevents double-prefixing `"Bearer Bearer …"`
7. **One HTTP choke point** with one Allure sub-step per call
8. **The CI pipeline** — same steps, same GitHub Pages layout (`/<run>/` + `/latest/`), `uv` instead of `npm ci`
