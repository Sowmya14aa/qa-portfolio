# Test Execution Summary — SauceDemo Manual Testing

## Overall Execution Metrics

| Metric | Count | Share |
|---|---:|---:|
| **Total Test Cases** | **37** | 100.0% |
| **Executed** | **31** | 83.8% |
| **Passed** | **24** | 64.9% of total (77.4% of executed) |
| **Failed** | **7** | 18.9% of total (22.6% of executed) |
| **Blocked** | **0** | 0.0% |
| **`Not executed`** | **6** | 16.2% |

## Breakdown by Account / Scope

| Group | Test Cases | Executed | Passed | Failed | Not Executed |
|---|---|---:|---:|---:|---:|
| Core / `standard_user` / `locked_out_user` | 27 | 25 | 24 | 1 | 2 |
| Exploratory `problem_user` defect checks | 6 | 6 | 0 | 6 | 0 |
| Extended (`performance_glitch_user`, `visual_user`, `error_user`, cross-browser, mobile) | 4 | 0 | 0 | 0 | 4 |

> **Why are 6 `problem_user` tests failing?** SauceDemo intentionally builds defects into the `problem_user` account so QA engineers can practice identifying, reproducing, and reporting bugs. The 1 failure under `standard_user` (`BUG-SD-001`) is a genuine UI-sync defect on **Reset App State**.

## Verified Defect Summary

| Severity | Count | Bug IDs |
|---|---:|---|
| Critical / P1 | 1 | `BUG-SD-006` |
| High / P2 | 5 | `BUG-SD-002`, `BUG-SD-003`, `BUG-SD-004`, `BUG-SD-005`, `BUG-SD-007` |
| Medium / P3 | 1 | `BUG-SD-001` |
| Low / P4 | 0 | — |
| **Total** | **7** | — |

## Items Explicitly Marked `Not executed`
- `TC-SD-018` — `Continue Shopping` button on `/cart.html`
- `TC-SD-025` — `Cancel` button on checkout step 1 and step 2
- `TC-SD-034` — `performance_glitch_user` login/load latency
- `TC-SD-035` — `visual_user` and `error_user` exploratory checks
- `TC-SD-036` — Cross-browser testing (Firefox, Edge, Safari)
- `TC-SD-037` — Mobile viewport responsive layout check (`375×812`)

## Conclusion
- For **`standard_user`**, all critical end-to-end e-commerce flows (login, sorting, product detail, cart add/remove, checkout validation, `$29.99 + $2.40 = $32.39` pricing calculation, order completion, and logout) **passed** (24/25 passed, 1 medium UI-sync defect `BUG-SD-001`).
- For **`problem_user`**, 6 genuine functional/UI defects (`BUG-SD-002`–`BUG-SD-007`) were reproduced and logged, including a Critical checkout blocker (`BUG-SD-006`).
- All remaining extended checks are transparently left as **`Not executed`**.
