# Rate Limiting & Pacing

## Server-Side Rate Limits

The play-qa.com API enforces three rate limiters:

| Limiter | Scope | Rate | Burst | Response on exceed |
|---|---|---|---|---|
| **GlobalRateLimiter** | All routes, per IP | 10 req/s | 20 | 429 `RATE_LIMIT_EXCEEDED` |
| **LoginRateLimiter** | POST `/login`, per IP | 5 req/min | 5 | 429 `RATE_LIMIT_EXCEEDED` |
| **CreateUserRateLimiter** | POST `/users/create`, per IP | ~100/min (Nginx zone) | 100 | 404 (not 429!) |

> The create-user Nginx zone returns **404**, not 429, when exceeded. This is intentional QA behavior — tests should detect it as unexpected.

---

## Pacing Strategy

The framework **sleeps pre-emptively** before rate-limited scenarios. There is no retry-on-429 logic anywhere. If the API is under load and the sleep is insufficient, the test fails — which is the correct behavior.

### The autouse fixture in `tests/conftest.py`

```python
def _labels(request, label_type: str) -> set[str]:
    return {m.args[0] for m in request.node.iter_markers("allure_label")
            if m.kwargs.get("label_type") == label_type and m.args}

@pytest.fixture(autouse=True)
def _rate_limit_pacing(request):
    if "Login" in _labels(request, "subSuite"):
        time.sleep(13)          # 5 login/min → one per 12 s + 1 s buffer
    elif "User_Management" in _labels(request, "suite"):
        time.sleep(2)
    yield
```

This is the port of the two tag-filtered `Before` hooks in the JS `accountsSteps.js`.

### Why Allure labels, not markers?

The Gherkin tags `@allure.label.suite:User_Management` etc. are converted by the `pytest_bdd_apply_tag` hook into `allure_label` markers (dots and colons cannot be pytest marker names). The pacing fixture reads those same markers, so:
- setting `@allure.label.suite:User_Management` once on the Feature header applies the 2 s sleep to every scenario in that file
- `TokenSecurityTests.feature` deliberately carries `suite:User_Management` (although its epic is `Authentication`) so its create-user calls inherit the 2 s pacing

---

## Adjusting Pacing

If you hit rate limits in CI (shared runner IPs):

1. Increase the sleep values in `tests/conftest.py::_rate_limit_pacing`
2. Or set `DISABLE_RATE_LIMIT=true` on the server (if you control it)

Against a private instance without rate limiting you can drop the fixture for faster runs. A full run currently takes **≈ 8 min 16 s** (181 scenarios), of which roughly 5.6 min are Login pacing sleeps.

---

## Global Rate Limit

The 10 req/s global limit applies to all routes. With single-threaded execution it is rarely hit. If you observe random 429s on non-login / non-create endpoints, add a small global sleep. Do **not** add `pytest-xdist` — parallel workers would share the IP budget and the `ScenarioContext` global store.
