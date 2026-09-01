# Tag Reference

Tags appear at the Feature level (inherited by all scenarios) and/or the Scenario level. pytest-bdd turns every tag into a pytest marker via the `pytest_bdd_apply_tag` hook — with one translation for Allure labels (below).

---

## Execution Tags

These control whether a scenario runs under the default marker filter in `pyproject.toml`:
`-m 'Run and not Ignore and not Bug and not NotImplemented'`

| Tag | Meaning | CI behavior |
|---|---|---|
| `@Run` | Include in standard run | ✅ Runs |
| `@Ignore` | Intentionally skipped | ❌ Excluded |
| `@Bug` | Known failing — tracked | ❌ Excluded |
| `@NotImplemented` | Placeholder scenario | ❌ Excluded |

---

## Test Type Tags

| Tag | pytest marker | Meaning |
|---|---|---|
| `@Smoke` | `-m Smoke` | Critical path — the minimum set to validate the API is working (17) |
| `@Positive` | `-m Positive` | Happy path — valid inputs, expected 2xx responses |
| `@Negative` | `-m Negative` | Error paths — invalid inputs, auth failures, 4xx responses |
| `@Flow` | `-m Flow` | Multi-step end-to-end scenario |

All eight execution/type markers are registered in `pyproject.toml` so pytest does not warn about unknown marks. Allure also records them as plain `tag` labels.

---

## Allure Label Tags

`@allure.label.<name>:<value>` cannot be a pytest marker name (dots, colons), so `tests/conftest.py` converts them:

```python
def pytest_bdd_apply_tag(tag, function):
    if tag.startswith("allure.label."):
        name, _, value = tag.removeprefix("allure.label.").partition(":")
        return pytest.mark.allure_label(value, label_type=name)(function)
    return None
```

`allure-pytest-bdd` reads `allure_label` markers and writes them as labels; the rate-limit pacing fixture reads the same markers.

### Report Hierarchy

| Tag | Allure panel | Example value |
|---|---|---|
| `@allure.label.epic:X` | Behaviors → Epic | `User_Lifecycle`, `Authentication`, `Mail_Service`, `System` |
| `@allure.label.suite:X` | Suites → Suite | `User_Management`, `Authentication`, `Mail_Service`, `Health_Check` |
| `@allure.label.subSuite:X` | Suites → SubSuite | `Create_User`, `Login`, `Token_Security`, `Basic_Auth`, `Mailbox_Create`, … |
| `@allure.label.story:X` | Stories | `Positive_Scenario`, `Negative_Scenario`, `End_to_End_Flow` |

### Severity

| Tag | Meaning |
|---|---|
| `@allure.label.severity:critical` | Must-pass — failure blocks release |
| `@allure.label.severity:normal` | Standard importance |
| `@allure.label.severity:minor` | Nice to have |

> `allure-pytest-bdd` also adds a `feature` label from the `Feature:` name. Because the explicit `suite` / `subSuite` labels are present, the Suites tree follows the tags — verified: 18 sub-suites with the exact per-feature scenario counts.

---

## All Epic / Suite / SubSuite Combinations

| Epic | Suite | SubSuite | Feature file |
|---|---|---|---|
| User_Lifecycle | User_Management | Create_User | CreateUserTests.feature |
| User_Lifecycle | User_Management | Get_User | GetUserTests.feature |
| User_Lifecycle | User_Management | List_Users | ListUsersTests.feature |
| User_Lifecycle | User_Management | User_Exists | UserExistsTests.feature |
| User_Lifecycle | User_Management | Update_User | UpdateUserTests.feature |
| User_Lifecycle | User_Management | Patch_User | PatchUserTests.feature |
| User_Lifecycle | User_Management | Delete_User | DeleteUserTests.feature |
| User_Lifecycle | User_Management | Options | OptionsTests.feature |
| Authentication | Authentication | Login | LoginTests.feature |
| Authentication | Authentication | Logout | LogoutTests.feature |
| Authentication | Authentication | Basic_Auth | BasicAuthTests.feature |
| Authentication | **User_Management** | Token_Security | TokenSecurityTests.feature |
| System | Health_Check | Availability | HealthTests.feature |
| Mail_Service | Mail_Service | Mailbox_Create | MailboxCreateTests.feature |
| Mail_Service | Mail_Service | Mailbox_Get | MailboxGetTests.feature |
| Mail_Service | Mail_Service | Mailbox_Delete | MailboxDeleteTests.feature |
| Mail_Service | Mail_Service | Mail_Send | MailSendTests.feature |
| Mail_Service | Mail_Service | Mail_Messages | MailMessagesTests.feature |

`Token_Security` is epic `Authentication` but suite `User_Management` so it inherits the 2 s create-user pacing.
