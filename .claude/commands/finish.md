---
description: Write the README and AI log, run all checks, commit and push
argument-hint: [things skipped for time]
---

1. Rewrite `README.md` with these sections:
   - system name and a one-paragraph summary; CI badge `![CI](../../actions/workflows/ci.yml/badge.svg)`
   - **What's built:** each feature with its endpoints and screens
   - **Architecture:** a mermaid diagram (PWA → API → H2) and a stack table
   - **Running it:** `make setup`, `make dev`, the app and `/docs` URLs, `make check`, `make docker`
   - **API:** a table from `docs/contract.md` (method, path, description, success, errors), plus a line on problem-detail errors with `requestId`
   - **Design decisions:** the main choices and why, linking `docs/adr/` and `docs/design/`
   - **How AI was used:** link `AI.md`
   - **Next steps:** everything skipped for time ($ARGUMENTS, plus anything we skipped this session), then auth, Postgres with Flyway, pagination, end-to-end tests, deployment
2. `AI.md`: one log row per step: what AI produced, and what I changed and why.
3. Run `make check` and fix failures.
4. Commit and push, then show me the commit and the CI status (`gh run list -L 1`).
