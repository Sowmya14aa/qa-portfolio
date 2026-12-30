# Project 1 — Manual Testing of SauceDemo

Manual functional, negative, and exploratory testing of **Swag Labs (SauceDemo)** (`https://www.saucedemo.com`), covering the complete QA documentation lifecycle from Test Plan to Bug Reports and Execution Summary.

## Deliverables

| File | Description |
|---|---|
| [`test-plan.md`](./test-plan.md) | Objectives, scope, test strategy, environment, entry/exit criteria, severity/priority guide, risks |
| [`test-cases.md`](./test-cases.md) / [`test-cases.csv`](./test-cases.csv) | 37 manual test cases across 8 requirements with exact observed outputs |
| [`traceability-matrix.md`](./traceability-matrix.md) / [`traceability-matrix.csv`](./traceability-matrix.csv) | Maps `REQ-01`–`REQ-08` to test cases, execution status, and bug IDs |
| [`bug-reports.md`](./bug-reports.md) | 7 genuinely reproduced defects with steps, expected vs actual, severity, and priority |
| [`test-execution-summary.md`](./test-execution-summary.md) | Exact counts (`24 Passed`, `7 Failed`, `0 Blocked`, `6 Not executed`) |

## Execution Snapshot

- **Total test cases:** 37
- **Executed:** 31 (**24 Passed**, **7 Failed**, **0 Blocked**)
- **`Not executed`:** 6 (extended checks clearly left unrun)
- **Verified bugs logged:** 7 (1 Critical, 5 High, 1 Medium)
  - Notable `standard_user` bug: [`BUG-SD-001`](./bug-reports.md#bug-sd-001) — *Reset App State* clears the cart badge but leaves the product button stuck on `Remove`.
  - Notable `problem_user` blocker: [`BUG-SD-006`](./bug-reports.md#bug-sd-006) — Typing Last Name overwrites First Name on checkout step 1, blocking order completion.

## How to Review
1. Start with [`test-plan.md`](./test-plan.md) for scope and strategy.
2. Open [`test-cases.csv`](./test-cases.csv) in Excel/Google Sheets or read [`test-cases.md`](./test-cases.md) directly on GitHub.
3. Check [`traceability-matrix.md`](./traceability-matrix.md) to verify requirement coverage.
4. Read [`bug-reports.md`](./bug-reports.md) for defect reproduction steps.
5. Check [`test-execution-summary.md`](./test-execution-summary.md) for final numbers.

## Next Step
This project is followed by **Project 2: API Testing of Restful-Booker** (Postman, Newman, REST Assured).
