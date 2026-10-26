# Allure Reporting

## Live Report

📊 **[https://romasky.github.io/play-api-python/latest/](https://romasky.github.io/play-api-python/latest/)**

The report is deployed to GitHub Pages after every workflow run on `main` (push, nightly schedule, manual dispatch).

---

## How It Works

1. `allure-pytest-bdd` (the Python adapter) is installed as a pytest plugin; `--alluredir allure-results` in `pyproject.toml` enables it for every run
2. Gherkin `@allure.label.*` tags become labels through the `pytest_bdd_apply_tag` hook in `tests/conftest.py` (the adapter itself only understands `allure_label` markers)
3. During the run, each scenario writes a `*-result.json` (allure2 format) plus `*-attachment.*` files to `allure-results/`
4. In CI, each of the six matrix jobs uploads its own `allure-results/`; the `report` job merges them (below)
5. `npx allure@3 generate allure-results -o allure-report` builds the HTML report with the **Awesome UI** (`allure.config.js`)
6. CI deploys `allure-report/` to GitHub Pages under `/<run-number>/` and `/latest/`

---

## Report Structure

### Suites View
Organised by the `suite` / `subSuite` labels from the Feature tags → scenario name. 13 suites, 45 sub-suites (one per feature file):

```
Suites
├── User_Management       Create_User · List_Users · List_Users_Query · Get_User · Optional_Auth_Reads ·
│                         User_Exists · Options · Update_User · Patch_User · Delete_User · Token_Security
├── Authentication        Login · Logout · Basic_Auth · JWT_Login · JWT_Me · JWT_Refresh · JWT_Decode · Store_Login
├── Administration        Create_Admin · Admin_Endpoints
├── Mail_Service          Mailbox_Create · Mailbox_Get · Mailbox_Delete · Mail_Send · Mail_Messages · Mail_Send_To
├── File_Storage          File_Upload · File_Access
├── Webhooks              Webhook_Inbox · Webhook_Capture
├── Bug_Hunting           Buggy_API · Bug_Reports
├── Chaos_Engineering     Chaos_Cache · Chaos_Timing · Chaos_Echo · Chaos_Flaky · Chaos_Transport · Chaos_Status
├── Challenges            Challenge_Catalog · Challenge_Solving
├── Health_Check          Availability
├── API_Discovery         API_Documents
├── Realtime              SSE_and_WebSocket
└── Recaptcha             Verify_Recaptcha
```

`Token_Security` (epic `Authentication`) sits under suite `User_Management` — see [Tag Reference](Tag-Reference).

### Behaviors View
Organised by **Epic → Story**, 10 epics:

```
Behaviors
├── User_Lifecycle        (189)
├── Authentication        (128)
├── Chaos_Engineering     (109)
├── Mail_Service          (95)
├── Bug_Hunting           (79)
├── Administration        (55)
├── Challenges            (39)
├── Webhooks              (39)
├── File_Storage          (38)
└── System                (28)
     each → Positive_Scenario · Negative_Scenario · End_to_End_Flow
```

Scenario Outline rows appear as separate results with distinct `historyId`s (the parameters are hashed in), so a 7-row outline shows 7 entries. Counts per file: [Feature Files & Coverage](Feature-Files-and-Coverage).

---

## Failure Categories

`allure-results/categories.json` (committed) maps failure messages to categories:

| Category | `matchedStatuses` | Message regex |
|---|---|---|
| **API Defects** | `failed` | AssertionError, expected/but was, should, mismatch |
| **Network & Connectivity Issues** | `broken`, `failed` | ECONNREFUSED, timeout, ETIMEDOUT, 429, RATE_LIMIT_EXCEEDED |
| **Test Infrastructure Errors** | `broken` | `.*` (catch-all) |

pytest semantics: an `AssertionError` → *failed*, any other exception → *broken*. A 2xx body that breaks its contract raises `ContractViolation`, a subclass of `AssertionError`, so it is an *API Defect*. `ctx.body()` returns non-JSON responses (a Cloudflare 521 page) as text so those failures stay assertions with a readable message instead of a `JSONDecodeError` (*broken*). A whole run failing that way is an origin outage — re-run later.

---

## HTTP Sub-Steps and Attachments

Every HTTP call creates an expandable sub-step `<METHOD> <path>` nested inside the Gherkin step. It is opened in one place — `request()` in `src/play_api/api/client.py`, which every service goes through:

```
▶ When Create mailbox with local_part "localPart" and save response as "response"
  ▶ POST /api/v1/mail/create
    📎 Request Body       (JSON)
    📎 Status             (TEXT)  201
    📎 Response Headers   (JSON)
    📎 Response Body      (JSON)
    ▶ Contract: MailboxResponse
```

| Attachment | When |
|---|---|
| `Query Params` | the call has params (a list of pairs, so repeated keys such as `filter=` stay visible) |
| `Request Headers` | headers were given — **as the step wrote them** (the wire value is trimmed, see [Authorization Header Testing](Authorization-Header-Testing#wire-level-note-h11-header-trim)) |
| `Request Body` | JSON (pretty), raw text, or `<N bytes>` for a binary body |
| `Multipart Files` | uploads — field, filename, byte count and content type per part, not the bytes |
| `Status`, `Response Headers` | every response |
| `Response Body` | pretty JSON; text / YAML as text; anything else as `<N bytes, content-type>` |
| `Redirect` | one per hop when a call follows redirects (`301 → /api/v1/chaos/redirect/…`) |
| `Timeout` | a client-side timeout (below) |

Text attachments over 64 KiB are truncated with a `… truncated (N chars in total)` note. The sub-step's duration includes any rate-limit pacing wait, because `pacing.throttle()` runs inside it ([Rate Limiting & Pacing](Rate-Limiting-and-Pacing)).

### The `Contract:` step

When a 2xx response has a JSON body and a contract is registered for that method + path (`contract_for()` in `models/responses/`), `request()` opens a nested `Contract: <ContractName>` step and validates the body against the strict pydantic contract. A violation fails that step with `ContractViolation` — inside the HTTP step that received the body — whatever the scenario asserts afterwards. 204 / 304 and HEAD responses carry no body, so nothing is checked. See [Models Reference](Models-Reference).

### Timeouts are green sub-steps

In the chaos timing scenarios a client read timeout is the *expected* outcome. `request()` attaches `Timeout` (`ReadTimeout after the 1 s client timeout`), lets the HTTP sub-step finish **green**, and re-raises after it; `play_api.timing.timed()` turns the exception into an `Outcome` that `Assert request "response" timed out` checks. A timeout in any other scenario still fails it — the step that made the call raises.

### Streams and WebSocket frames

| Sub-step | Source | Attachments |
|---|---|---|
| `GET /api/v1/sse/progress (stream)` | `client.stream()` | `Status`; the service adds `SSE events` (all parsed `event` / `data` pairs) |
| `WebSocket connect /api/v1/ws/echo` | `services/realtime.py` | — |
| `WebSocket receive (JSON)` | `WsSession.receive_json()` | `Frame` |
| `WebSocket echo (text)` / `WebSocket echo (binary)` | `WsSession.echo()` | `Reply` |

httpx cannot speak WebSocket, so `/ws/echo` uses the `websockets` sync client; the handshake sub-step name is what `tools/spec_coverage.py` counts as the `GET /ws/echo` call ([Spec Drift & Coverage](Spec-Drift-and-Coverage)).

allure-python has no per-step *parameters*, so per-call data are small attachments; `allure.attach` is synchronous, so attachments always land inside the step that created them.

---

## Report UI: Allure Awesome

`allure.config.js` in the project root selects the Allure 3 **Awesome** plugin:

```js
module.exports = {
  plugins: ["awesome"],
};
```

The generator is the `allure` npm package (pure JavaScript, no JVM required) — the only reason Node is installed in CI.

---

## CI: Merging the Matrix Artifacts

Each test job (one per epic group) uploads `allure-results-<group>-<run_attempt>`. The `report` job then:

1. checks out the repo (brings the committed `allure-results/categories.json`)
2. downloads every artifact matching `allure-results-*-<run_attempt>` into one `allure-results/` (`merge-multiple: true`) — only **this attempt's** results, so a re-run never mixes in an earlier attempt
3. runs `tools/spec_coverage.py --min 100` on the merged directory (default marker expression only)
4. generates the report and uploads the merged results as `allure-merged-<run_number>-<run_attempt>` (deliberately outside the `allure-results-*` pattern)
5. on `main`, copies the report to `deploy-root/<run_number>` and `deploy-root/latest` and pushes them to `gh-pages`

The report job runs whenever the test jobs ran (`if: always()`), so a red run still gets its report. See [CI/CD](CI-CD).

---

## Local Report Generation

```bash
uv run pytest -m Smoke                       # or a full run / --epic X
npx --yes allure@3 generate allure-results -o allure-report
npx --yes allure@3 open allure-report
```

Local `allure-results/` **accumulates** across runs. To start with a clean results directory keep `categories.json`:

```bash
find allure-results -type f ! -name categories.json -delete
```

(never `--clean-alluredir` — it would delete the committed `categories.json`).

---

## GitHub Pages Structure

Each CI run on `main` deploys to its own directory:
```
gh-pages branch
├── 1/        ← run 1
├── 2/        ← run 2
├── …
└── latest/   ← always the most recent run
```

Both `/<run-number>/` and `/latest/` are pushed in a single `gh-pages` commit per CI run (`keep_files: true` keeps the older runs). Pages is configured with source `gh-pages` / `/`.
