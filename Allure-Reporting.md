# Allure Reporting

## Live Report

📊 **[https://romasky.github.io/play-api-python/latest/](https://romasky.github.io/play-api-python/latest/)**

The report is auto-deployed to GitHub Pages after every push to `main`.

---

## How It Works

1. `allure-pytest-bdd` (the Python adapter) is installed as a pytest plugin; `--alluredir allure-results` in `pyproject.toml` enables it for every run
2. Gherkin `@allure.label.*` tags become labels through the `pytest_bdd_apply_tag` hook in `tests/conftest.py` (the adapter itself only understands `allure_label` markers)
3. During the run, each scenario writes a `*-result.json` (allure2 format) plus `*-attachment.*` files to `allure-results/`
4. After the run, `npx allure@3 generate allure-results -o allure-report` builds the HTML report with the **Awesome UI** (`allure.config.js`) — the same Allure 3 CLI the JS project uses
5. CI deploys `allure-report/` to GitHub Pages under `/<run-number>/` and `/latest/`

---

## Report Structure

### Suites View
Organised by the `suite` / `subSuite` labels from the Feature tags → scenario name:

```
Suites
├── User_Management
│   ├── Create_User            ← @allure.label.subSuite
│   │   ├── Create user with minimal required fields returns 201
│   │   └── …
│   └── Token_Security
├── Authentication
│   ├── Login
│   ├── Logout
│   └── Basic_Auth
├── Mail_Service
└── Health_Check
```

### Behaviors View
Organised by **Epic → Story**:

```
Behaviors
├── User_Lifecycle
│   ├── Positive_Scenario
│   ├── Negative_Scenario
│   └── End_to_End_Flow
├── Authentication
├── Mail_Service
└── System
```

Scenario Outline rows appear as separate results with distinct `historyId`s (the parameters are hashed in), so a 7-row outline shows 7 entries.

---

## Failure Categories

`allure-results/categories.json` (identical to the JS project) maps failure messages to categories:

| Category | `matchedStatuses` | Message regex |
|---|---|---|
| **API Defects** | `failed` | AssertionError, expected/but was, should, mismatch |
| **Network & Connectivity Issues** | `broken`, `failed` | ECONNREFUSED, timeout, ETIMEDOUT, 429, RATE_LIMIT_EXCEEDED |
| **Test Infrastructure Errors** | `broken` | `.*` (catch-all) |

pytest semantics: an `AssertionError` → *failed*, any other exception → *broken*. `ctx.body()` returns non-JSON responses (a Cloudflare 521 page) as text so those failures stay assertions (*API Defects*) with a readable message instead of a `JSONDecodeError` (*broken*).

---

## Step-Level Attachments

Every HTTP call creates an expandable sub-step nested inside the Gherkin step, with JSON/TEXT attachments — matching the Java and JS report style:

```
▶ Given Create minimal user and save response as "createRes"
  ▶ POST /api/v1/users/create
    📎 Request Body    (JSON)
    📎 Status          (TEXT)  201
    📎 Response Body   (JSON)
```

Implemented once in `src/play_api/api/client.py` — every verb goes through `request()`:

```python
with allure.step(f"{method} {path}"):
    if params:  allure.attach(json.dumps(params, indent=2), "Query Params", allure.attachment_type.JSON)
    if headers: allure.attach(json.dumps(headers, indent=2), "Request Headers", allure.attachment_type.JSON)
    if body is not None:
        allure.attach(json.dumps(body, indent=2, ensure_ascii=False), "Request Body", allure.attachment_type.JSON)

    wire_headers = {k: v.strip() for k, v in headers.items()} if headers else headers
    response = _client.request(method, path, json=body, params=params, headers=wire_headers)

    allure.attach(str(response.status_code), "Status", allure.attachment_type.TEXT)
    if response.content:
        …attach pretty JSON, or the raw text if the body is not JSON…
    return response
```

Differences from the JS client: allure-python has no per-step *parameters* (`ctx.parameter`), so `path`/`headers`/`status` are small attachments instead; and `allure.attach` is synchronous, so the "attachment after step closed" race that had to be guarded in JS does not exist.

---

## Report UI: Allure Awesome

`allure.config.js` in the project root selects the Allure 3 **Awesome** plugin:

```js
module.exports = { plugins: ["awesome"] };
```

The generator is the `allure` npm package (pure JS, no Java) — the only reason Node is installed in CI.

---

## Local Report Generation

```bash
uv run pytest -m Smoke                       # or a full run
npx --yes allure@3 generate allure-results -o allure-report
npx --yes allure@3 open allure-report
```

To start a run with a clean results directory keep `categories.json`:

```bash
find allure-results -type f ! -name categories.json -delete
```

(never `--clean-alluredir`).

---

## GitHub Pages Structure

Each CI run deploys to its own directory:
```
gh-pages branch
├── 1/        ← run 1
├── 2/        ← run 2
├── …
└── latest/   ← always the most recent run
```

Both `/<run-number>/` and `/latest/` are pushed in a single `gh-pages` commit per CI run. Pages is configured with source `gh-pages` / `/`.
