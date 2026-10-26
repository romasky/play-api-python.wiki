# Tag Reference

Tags appear at the Feature level (inherited by all scenarios) and/or the Scenario level. pytest-bdd turns every tag into a pytest marker via the `pytest_bdd_apply_tag` hook — with one translation for Allure labels (below). In the current feature set the `epic` / `suite` / `subSuite` labels sit on the Feature line, the type tags, `story` and `severity` on each Scenario.

---

## Execution Tags

These control whether a scenario runs under the default marker filter in `pyproject.toml`:
`-m 'Run and not Ignore and not Bug and not NotImplemented'`

| Tag | Meaning | CI behavior |
|---|---|---|
| `@Run` | Include in standard run (every one of the 799 scenarios carries it) | ✅ Runs |
| `@Ignore` | Intentionally skipped | ❌ Excluded |
| `@Bug` | Known failing — tracked | ❌ Excluded |
| `@NotImplemented` | Placeholder scenario | ❌ Excluded |

No scenario carries `@Ignore`, `@Bug` or `@NotImplemented` at the moment. The CI workflow accepts another marker expression through `workflow_dispatch` (input `markers`); the 100 % spec-coverage gate only applies to the default expression.

---

## Test Type Tags

| Tag | pytest marker | Scenarios | Meaning |
|---|---|---|---|
| `@Smoke` | `-m Smoke` | 92 | Critical path — the minimum set to validate the API is working |
| `@Positive` | `-m Positive` | 345 | The endpoint behaves as designed |
| `@Negative` | `-m Negative` | 428 | Error paths — invalid inputs, auth failures; **must assert status and `error.code`** |
| `@Flow` | `-m Flow` | 26 | Multi-step end-to-end scenario |

Every scenario is exactly one of `@Positive` / `@Negative` / `@Flow` (345 + 428 + 26 = 799); `@Smoke` comes on top. All eight execution/type markers are registered in `pyproject.toml` so pytest does not warn about unknown marks. Allure also records them as plain `tag` labels.

### `@Positive` with an error status

`@Positive` means "the endpoint does what it is for", not "2xx". Where the designed behaviour IS an error status, the scenario stays `@Positive` and the feature says so in a comment:

```gherkin
  # @Positive on purpose: answering 504 after the hold IS the endpoint's success behaviour
  @Run @Positive @allure.label.story:Positive_Scenario
  Scenario: The gateway timeout holds, then answers 504 (with a Cloudflare page, not the documented JSON)
```

The two cases today are `ChaosTimingTests.feature` (`/chaos/timeout` → 504) and `ChaosFlakyTests.feature` (seed 20 → the planned 500). Client read timeouts in `ChaosTimingTests` are `@Positive` too — the timeout is the asserted outcome (`Assert request "response" timed out`).

---

## Allure Label Tags

`@allure.label.<name>:<value>` cannot be a pytest marker name (dots, colons), so `tests/conftest.py` converts them:

```python
ALLURE_LABEL_PREFIX = "allure.label."

def pytest_bdd_apply_tag(tag: str, function):
    if tag.startswith(ALLURE_LABEL_PREFIX):
        name, _, value = tag.removeprefix(ALLURE_LABEL_PREFIX).partition(":")
        return pytest.mark.allure_label(value, label_type=name)(function)
    return None  # default: pytest.mark.<tag>
```

`allure-pytest-bdd` reads `allure_label` markers and writes them as labels. The same markers drive `--epic` selection (below). They no longer drive rate-limit pacing — that is per endpoint now, see [Rate Limiting & Pacing](Rate-Limiting-and-Pacing).

### Report Hierarchy

| Tag | Allure panel | Values |
|---|---|---|
| `@allure.label.epic:X` | Behaviors → Epic | the 10 epics below |
| `@allure.label.suite:X` | Suites → Suite | `User_Management`, `Authentication`, `Administration`, `Mail_Service`, `File_Storage`, `Webhooks`, `Bug_Hunting`, `Chaos_Engineering`, `Challenges`, `Health_Check`, `API_Discovery`, `Realtime`, `Recaptcha` |
| `@allure.label.subSuite:X` | Suites → SubSuite | one per feature file (45) |
| `@allure.label.story:X` | Stories | `Positive_Scenario`, `Negative_Scenario`, `End_to_End_Flow` |

### Severity

| Tag | Used on | Meaning |
|---|---|---|
| `@allure.label.severity:critical` | 185 scenarios | Must-pass — a failure is a real security or contract break (auth bypass, cross-account write, core CRUD, token lifecycle) |
| *(no severity tag)* | most scenarios | Allure's default, normal |
| `@allure.label.severity:normal` | 7 scenarios | Explicit normal — kept on a few Smoke positives of the original suite (Basic auth, list users, exists, options, mailbox get / delete, mail messages) |

The convention: tag `severity:critical` only where it applies; otherwise leave the tag off. `minor` / `blocker` / `trivial` are not used.

> `allure-pytest-bdd` also adds a `feature` label from the `Feature:` name. Because the explicit `suite` / `subSuite` labels are present, the Suites tree follows the tags — one sub-suite per feature file.

---

## The 10 Epics with Suites and SubSuites

| Epic | Suite | SubSuite | Feature file |
|---|---|---|---|
| User_Lifecycle | User_Management | Create_User | CreateUserTests.feature |
| User_Lifecycle | User_Management | List_Users | ListUsersTests.feature |
| User_Lifecycle | User_Management | List_Users_Query | ListUsersQueryTests.feature |
| User_Lifecycle | User_Management | Get_User | GetUserTests.feature |
| User_Lifecycle | User_Management | Optional_Auth_Reads | OptionalAuthReadTests.feature |
| User_Lifecycle | User_Management | User_Exists | UserExistsTests.feature |
| User_Lifecycle | User_Management | Options | OptionsTests.feature |
| User_Lifecycle | User_Management | Update_User | UpdateUserTests.feature |
| User_Lifecycle | User_Management | Patch_User | PatchUserTests.feature |
| User_Lifecycle | User_Management | Delete_User | DeleteUserTests.feature |
| Authentication | Authentication | Login | LoginTests.feature |
| Authentication | Authentication | Logout | LogoutTests.feature |
| Authentication | Authentication | Basic_Auth | BasicAuthTests.feature |
| Authentication | Authentication | JWT_Login | JwtLoginTests.feature |
| Authentication | Authentication | JWT_Me | JwtMeTests.feature |
| Authentication | Authentication | JWT_Refresh | JwtRefreshTests.feature |
| Authentication | Authentication | JWT_Decode | JwtDecodeTests.feature |
| Authentication | Authentication | Store_Login | StoreLoginTests.feature |
| Authentication | **User_Management** | Token_Security | TokenSecurityTests.feature |
| Administration | Administration | Create_Admin | CreateAdminTests.feature |
| Administration | Administration | Admin_Endpoints | AdminTests.feature |
| Mail_Service | Mail_Service | Mailbox_Create | MailboxCreateTests.feature |
| Mail_Service | Mail_Service | Mailbox_Get | MailboxGetTests.feature |
| Mail_Service | Mail_Service | Mailbox_Delete | MailboxDeleteTests.feature |
| Mail_Service | Mail_Service | Mail_Send | MailSendTests.feature |
| Mail_Service | Mail_Service | Mail_Messages | MailMessagesTests.feature |
| Mail_Service | Mail_Service | Mail_Send_To | MailSendToTests.feature |
| File_Storage | File_Storage | File_Upload | FileUploadTests.feature |
| File_Storage | File_Storage | File_Access | FileAccessTests.feature |
| Webhooks | Webhooks | Webhook_Inbox | WebhookInboxTests.feature |
| Webhooks | Webhooks | Webhook_Capture | WebhookCaptureTests.feature |
| Bug_Hunting | Bug_Hunting | Buggy_API | BuggyApiTests.feature |
| Bug_Hunting | Bug_Hunting | Bug_Reports | BugReportTests.feature |
| Chaos_Engineering | Chaos_Engineering | Chaos_Cache | ChaosCacheTests.feature |
| Chaos_Engineering | Chaos_Engineering | Chaos_Timing | ChaosTimingTests.feature |
| Chaos_Engineering | Chaos_Engineering | Chaos_Echo | ChaosEchoTests.feature |
| Chaos_Engineering | Chaos_Engineering | Chaos_Flaky | ChaosFlakyTests.feature |
| Chaos_Engineering | Chaos_Engineering | Chaos_Transport | ChaosTransportTests.feature |
| Chaos_Engineering | Chaos_Engineering | Chaos_Status | ChaosStatusTests.feature |
| Challenges | Challenges | Challenge_Catalog | ChallengesTests.feature |
| Challenges | Challenges | Challenge_Solving | ChallengeFlowTests.feature |
| System | Health_Check | Availability | HealthTests.feature |
| System | API_Discovery | API_Documents | ApiDocsTests.feature |
| System | Realtime | SSE_and_WebSocket | RealtimeTests.feature |
| System | Recaptcha | Verify_Recaptcha | RecaptchaTests.feature |

`Token_Security` is epic `Authentication` but suite `User_Management` — a leftover from the time pacing was keyed on the suite label; it is harmless and kept so the report tree stays stable. Scenario counts per file and epic: [Feature Files & Coverage](Feature-Files-and-Coverage).

---

## Selecting by Epic: `--epic`

`tests/conftest.py` adds a repeatable `--epic` option; `pytest_collection_modifyitems` keeps only the items whose `allure_label` epic is one of the given values and reports the rest as deselected:

```bash
uv run pytest --epic Chaos_Engineering
uv run pytest --epic Administration --epic Challenges --epic System
```

The CI test matrix is built from it — six jobs, one runner (one IP, its own rate-limit budget) each:

| Matrix group | `--epic` |
|---|---|
| users | User_Lifecycle |
| auth | Authentication |
| admin-challenges-system | Administration, Challenges, System |
| files | File_Storage |
| webhooks | Webhooks |
| mail-bugs-chaos | Mail_Service, Bug_Hunting, Chaos_Engineering |

Two guards keep this complete: `tools/check_steps.py` fails on a feature file without an `@allure.label.epic:` tag, and the CI `lint` job fails when an epic that appears in the features is missing from the matrix (`grep -- "--epic $epic"` over `.github/workflows/test.yml`). A new epic therefore has to be added to the matrix in the same change. See [CI/CD](CI-CD).
