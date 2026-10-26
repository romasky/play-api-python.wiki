# Spec Drift & Coverage

Three offline-or-read-only tools in `tools/` answer three questions a test suite usually leaves open:

| Tool | Question | Network | In CI |
|---|---|---|---|
| `tools/spec_drift.py` | Is the live Swagger still the spec the tests were written against? | one GET of `/swagger/doc.json` | `spec-drift` job — fails the workflow, does not block the tests |
| `tools/spec_coverage.py` | Which spec operations did this run actually call? | none (reads `allure-results/`) | `report` job — `--min 100` gate |
| `tools/check_steps.py` | Does every Gherkin step match exactly one step definition? | none | `lint` job — before any test runs |

`tools/_spec.py` holds the shared plumbing (snapshot path `docs/openapi.json`, `iter_operations()` over the methods GET / PUT / POST / DELETE / OPTIONS / HEAD / PATCH).

---

## `tools/spec_drift.py` — live Swagger vs snapshot

The suite's expectations were derived from a snapshot of the Swagger spec, committed as `docs/openapi.json` (79 operations). `spec_drift.py` downloads the live spec from `<BASE_URL>/swagger/doc.json` (served next to the API, not under `/api/v1` — so it is fetched directly, without an Allure step or a contract) and compares the two **per operation and per documented response code**.

```bash
uv run python tools/spec_drift.py             # exit 1 on drift
uv run python tools/spec_drift.py --update    # accept the live spec as the new snapshot
```

Each operation is reduced to `"<METHOD> <path template>"` → its set of response codes, and the diff prints one line per change:

| Prefix | Meaning |
|---|---|
| `+ GET /new/path  (new operation: 200, 400)` | operation added to the live spec |
| `- GET /old/path  (operation removed)` | operation gone from the live spec |
| `~ PUT /users/update/{id}  responses +403` | response codes added (`+`) or removed (`-`) |

The case it was built for — 2026-10-23, when the API team added `403` to the user write endpoints (Feature 17) — would have read like this:

```
~ DELETE /users/delete/{id}  responses +403
~ PATCH /users/patch/{id}  responses +403
~ POST /users/logout/{id}  responses +403
~ PUT /users/update/{id}  responses +403
4 change(s) vs docs/openapi.json
```

— the exact operations and codes that moved, instead of several scenarios failing in the nightly run with "expected 401, got 403". A clean run prints `OK — live spec matches snapshot`.

**Workflow on drift:** update the features, contracts and `docs/API_REFERENCE.md` for every reported line, then run `--update` (it rewrites the snapshot and prints the new operation count) and commit the snapshot with the changes.

The tool compares operations and status codes only — schema changes inside a response are caught by the strict 2xx contracts at run time ([Models Reference](Models-Reference)).

---

## `tools/spec_coverage.py` — which operations a run called

Every HTTP call is an Allure sub-step named `<METHOD> /api/v1/<path>` (see [Allure Reporting](Allure-Reporting#http-sub-steps-and-attachments)), so the results directory is the evidence. The tool walks every `*-result.json` (nested steps included), collects the called method + path (query string dropped), and maps each call onto the snapshot's path templates:

- a template becomes a regex — `/users/get/{id}` → `^/api/v1/users/get/[^/]+$`
- a streaming call (`GET /api/v1/sse/progress (stream)`) counts like an ordinary one
- the WebSocket handshake sub-step `WebSocket connect /api/v1/ws/echo` counts as `GET /ws/echo`

### Attribution: the most specific template wins

A call can match more than one template — `/chaos/redirect/done` matches both `/chaos/redirect/done` and `/chaos/redirect/{n}`. `owner()` attributes each call to **exactly one** operation, the candidate with the fewest `{…}` placeholders, so calling `/done` covers `…/done` and does not also mark `…/{n}` as covered. Without that rule coverage would be overstated.

```bash
uv run python tools/spec_coverage.py                         # reads allure-results/
uv run python tools/spec_coverage.py --min 100               # exit 1 below 100 %
uv run python tools/spec_coverage.py --results path/to/dir   # another results directory
```

Output: one `NOT CALLED <METHOD> <path>` line per uncovered operation, then the total — currently `79/79 spec operations called (100.0 %)`.

### The CI 100 % gate

The `report` job merges the results of the six matrix jobs and runs `spec_coverage.py --min 100`, so a change that stops calling any Swagger operation fails CI. The gate only runs with the default marker expression (`Run and not Ignore and not Bug and not NotImplemented`) — a manual dispatch with a narrower `-m` would legitimately call fewer operations.

### Caveat: local `allure-results/` accumulates

Locally, `allure-results/` is never cleaned automatically (and `--clean-alluredir` must not be used — it deletes the committed `categories.json`). The number therefore reflects **every local run since the last cleanup**, not the last one. For an honest figure, start from a fresh directory:

```bash
find allure-results -type f ! -name categories.json -delete
uv run pytest
uv run python tools/spec_coverage.py
```

CI does not have this problem: the report job downloads only the current attempt's artifacts.

---

## `tools/check_steps.py` — offline step check

`pytest --co` collects scenarios, but pytest-bdd 8 resolves step definitions only at **runtime**, one scenario at a time — an undefined step surfaces after real HTTP calls, and an *ambiguous* one (two definitions match) is never reported: one silently wins. `check_steps.py` closes that gap without touching the API:

1. imports every step module listed in `tests.conftest.pytest_plugins` (the authoritative list) and collects their definitions
2. renders every scenario of every feature file — Outline rows included — and matches each step against the definitions, honouring pytest-bdd's keyword typing (`@step` matches any keyword; `@given` / `@when` / `@then` only their own, `And` inheriting the previous one)
3. checks that every feature file has an `@allure.label.epic:` tag

```bash
uv run python tools/check_steps.py
```

```
259 step definitions, 799 scenarios, 4131 steps
OK (0 unused)
```

| Report line | Meaning | Fatal |
|---|---|---|
| `MISSING   <file>:<line> [<type>] <step>` | no definition matches | ✅ exit 1 |
| `AMBIGUOUS <step> -> [defs…]` | more than one definition matches | ✅ exit 1 |
| `NO EPIC   <file>` | feature without an epic — the CI matrix selects by `--epic`, so it would never run there | ✅ exit 1 |
| `UNUSED    <module>.<function>` | a definition no feature uses — a dead-code candidate | ❌ informational |

Ambiguity is a real risk with `parsers.parse`: its `{x}` is a lazy `.+?` that can swallow quotes, so `… for "{id}" and save …` also matches `… for "a" with raw auth header "b" and save …`. The `quoted()` parser in `tests/steps/support.py` prevents this (each `"{x}"` matches a quote-free string); `check_steps.py` is what proves it — it found one latent overlap in the original mail steps.

It runs first in the CI `lint` job, next to ruff, mypy and the "every epic is in the test matrix" check. See [CI/CD](CI-CD) and [Tag Reference](Tag-Reference#selecting-by-epic---epic).
