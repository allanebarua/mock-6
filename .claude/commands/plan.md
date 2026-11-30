---
description: Draft the API contract and plan from the brief, then stop
argument-hint: <the brief>
---

Brief: $ARGUMENTS

Draft `docs/contract.md`, the single source both halves build against:
- **Entities:** fields, types and which are required; enums and allowed status transitions.
- **Uniqueness:** what makes a record unique, and its scope (e.g. reference per hospital, not globally).
- **Derived values:** don't store anything that can be calculated from stored fields (age from date of birth). Store a value only when it must not change later (the premium agreed at quote time), and say so.
- **Endpoints:** method, path, request JSON, response JSON, success status, error statuses.
- **Rules table:** every rule in the brief, one row each: rule | where it's enforced | test, including boundary values.
- **Screens:** what each one shows and lets the user do.

Then summarise in at most 10 bullets, list anything in the brief that's ambiguous, and stop. No code until I approve.
