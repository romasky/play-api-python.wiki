# play-api-python Wiki

Welcome to the **play-api-python** project wiki — a complete reference for the Python BDD API test automation framework for [play-qa.com](https://www.play-qa.com): **799 Gherkin scenarios in 45 feature files, calling all 79 of the 79 operations** in the [Swagger spec](https://play-qa.com/swagger/index.html) (measured by `tools/spec_coverage.py`, enforced at 100 % in CI).

It covers users and admin, opaque-token / JWT / Basic / store authentication, temporary mail with an SMTP simulator, file storage, webhooks, bug reports against an intentionally buggy API, chaos engineering, guided challenges, Server-Sent Events, WebSocket and reCAPTCHA.

## Navigation

| Page | Description |
|---|---|
| [Project Overview](Project-Overview) | Goals, scope and design philosophy |
| [Getting Started](Getting-Started) | Installation with `uv`, the lint gate, running tests, tools, Allure locally |
| [Project Structure](Project-Structure) | Directory layout and what each file does |
| [Architecture](Architecture) | Layer-by-layer breakdown: steps → services → client, contracts, helpers |
| [API Domains](API-Domains) | What each API area covers and how it is tested |
| [Scenario Context](Scenario-Context) | How the global/local variable system works |
| [Step Definitions Reference](Step-Definitions-Reference) | All available Gherkin steps |
| [Models Reference](Models-Reference) | pydantic request models, factories and strict response contracts |
| [Authorization Header Testing](Authorization-Header-Testing) | Bearer / raw / no-auth variants, Token Security and Basic Auth suites |
| [Feature Files & Coverage](Feature-Files-and-Coverage) | All 45 feature files and scenario counts (799) |
| [Spec Drift & Coverage](Spec-Drift-and-Coverage) | Live Swagger vs snapshot, and which spec operations a run called |
| [Tag Reference](Tag-Reference) | All Gherkin / pytest / Allure tags and their meaning |
| [Rate Limiting & Pacing](Rate-Limiting-and-Pacing) | How tests handle server-side rate limits |
| [Allure Reporting](Allure-Reporting) | Report structure, categories, GitHub Pages |
| [CI/CD](CI-CD) | GitHub Actions workflow explained |
| [Configuration Reference](Configuration-Reference) | `.env` variables, `pyproject.toml` pytest options, `--epic` |

---

## Quick Links

- 📊 [Latest Allure Report](https://romasky.github.io/play-api-python/latest/)
- 🔗 [GitHub Repository](https://github.com/romasky/play-api-python)
- 🌐 [play-qa.com](https://www.play-qa.com)
- 📖 [Swagger UI](https://play-qa.com/swagger/index.html)
