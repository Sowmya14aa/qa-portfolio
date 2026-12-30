# Requirements Traceability Matrix (RTM) — SauceDemo

Spreadsheet-friendly version: [`traceability-matrix.csv`](./traceability-matrix.csv)

| Req ID | Requirement Summary | Linked Test Cases | Executed | Passed | Failed | Not Executed | Linked Bugs |
|---|---|---|---:|---:|---:|---:|---|
| `REQ-01` | Authentication & protected route access | `TC-SD-001` – `TC-SD-008` | 8 | 8 | 0 | 0 | — |
| `REQ-02` | Product catalog display & sorting | `TC-SD-009` – `TC-SD-013` | 5 | 5 | 0 | 0 | — |
| `REQ-03` | Product detail page & back navigation | `TC-SD-014` – `TC-SD-015` | 2 | 2 | 0 | 0 | — |
| `REQ-04` | Shopping cart add, remove & badge updates | `TC-SD-016` – `TC-SD-018` | 2 | 2 | 0 | 1 | — |
| `REQ-05` | Checkout validation, totals & completion | `TC-SD-019` – `TC-SD-025` | 6 | 6 | 0 | 1 | — |
| `REQ-06` | Sidebar navigation & Reset App State | `TC-SD-026` – `TC-SD-027` | 2 | 1 | 1 | 0 | `BUG-SD-001` |
| `REQ-07` | Exploratory defect checks (`problem_user`) | `TC-SD-028` – `TC-SD-033` | 6 | 0 | 6 | 0 | `BUG-SD-002` – `BUG-SD-007` |
| `REQ-08` | Extended users, cross-browser & mobile checks | `TC-SD-034` – `TC-SD-037` | 0 | 0 | 0 | 4 | — |
| **Total** | **All Requirements** | **37 Test Cases** | **31** | **24** | **7** | **6** | **7 Bugs** |

## Coverage Check
- **Requirements with at least 1 test case:** `8 / 8` (100% mapped)
- **Requirements executed in this cycle:** `7 / 8` (`REQ-08` is planned and marked `Not executed`)
- **Failed test cases traced to a bug report:** `7 / 7` (100%)
