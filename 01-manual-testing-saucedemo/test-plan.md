# Test Plan — SauceDemo Manual Testing

| Field | Value |
|---|---|
| **Document ID** | `TP-SD-001` |
| **Application Under Test (AUT)** | Swag Labs (SauceDemo) — `https://www.saucedemo.com` |
| **Test Level** | System Testing / Functional & Exploratory Testing |
| **Test Approach** | Manual Black-Box Testing |
| **Version** | `1.0` |
| **Prepared By** | QA Portfolio Author |

---

## 1. Objectives

Verify that the core e-commerce workflows of SauceDemo behave as expected for end users, validate negative and boundary inputs, confirm security basics on protected routes, and identify genuine functional defects using standard test accounts provided publicly by SauceDemo.

## 2. Scope

### In Scope
- **Authentication & Authorization (`REQ-01`):** Empty fields, missing password, invalid credentials, locked-out account, valid login, logout, and direct access to protected routes while logged out.
- **Product Catalog & Sorting (`REQ-02`):** Product listing display, names, prices, images, and sort dropdown (`A–Z`, `Z–A`, `Price low–high`, `Price high–low`).
- **Product Detail Page (`REQ-03`):** Viewing individual product details and returning to inventory.
- **Shopping Cart (`REQ-04`):** Adding items, removing items, cart badge count updates, and cart contents verification.
- **Checkout Flow (`REQ-05`):** Form field validations (empty, missing last name, missing postal code), checkout overview price/tax/total calculations, order completion confirmation, and returning home.
- **Navigation Menu & App State Reset (`REQ-06`):** Sidebar menu links (`All Items`, `About`, `Logout`, `Reset App State`) and state reset consistency.
- **Defect Exploration with `problem_user` (`REQ-07`):** Checking known anomaly areas (images, sorting, product links, add/remove buttons, checkout form inputs) using SauceDemo's intentionally buggy demo account.

### Out of Scope
- Payment gateway processing (SauceDemo is a simulated storefront with no real payments).
- Performance / load testing (covered separately in Project 5 on localhost OpenCart).
- Backend database integrity checks (no database access on SauceDemo).
- Cross-browser matrix testing on Safari/Firefox/mobile physical devices (marked `Not executed` unless performed).
- Accessibility (WCAG) full audit and penetration testing.

## 3. Test Environment & Test Data

- **URL:** `https://www.saucedemo.com`
- **Browser:** Built-in Chromium webview browser
- **Test Accounts:** SauceDemo intentionally displays its public demo usernames and shared demo password on the login page itself. No private credentials or tokens are used or stored.
  - `standard_user` — normal happy-path baseline account
  - `locked_out_user` — locked account negative test
  - `problem_user` — exploratory defect-detection account
  - Password: *(use the public demo password shown directly on the SauceDemo login page)*

## 4. Test Strategy & Techniques

- **Equivalence Partitioning & Negative Testing:** Valid vs invalid vs empty credentials and checkout form fields.
- **Positive End-to-End Flows:** Login → Browse → Sort → Add to Cart → Remove → Checkout → Finish → Logout.
- **State Transition Checks:** Cart badge and button label transitions (`Add to cart` ↔ `Remove`) including after `Reset App State`.
- **Exploratory / Error Guessing:** Testing `problem_user` for UI mismatches, broken links, stuck controls, and corrupted inputs.

## 5. Entry & Exit Criteria

### Entry Criteria
- SauceDemo URL is reachable in the browser.
- Public demo login credentials are available on the login screen.
- Test cases and traceability matrix are drafted and reviewed.

### Exit Criteria
- All planned test cases are assigned an accurate status (`Passed`, `Failed`, `Blocked`, or `Not executed`).
- Every genuinely reproduced defect is documented with clear steps to reproduce, expected vs actual result, severity, and priority.
- Test execution summary counts match the test case log 100%.

## 6. Defect Severity & Priority Definitions

| Level | Severity (Technical Impact) | Priority (Business Urgency) |
|---|---|---|
| **Critical / P1** | Core flow completely blocked, data loss, or crash with no workaround | Must be fixed immediately before release |
| **High / P2** | Major feature broken (e.g., checkout cannot complete, add-to-cart fails) | Fix in current release cycle |
| **Medium / P3** | Feature works partially or UI state is inconsistent with a workaround | Fix in next planned cycle |
| **Low / P4** | Cosmetic issue, minor wording, or edge-case glitch | Fix when capacity allows |

## 7. Risks & Assumptions

- **Risk:** SauceDemo is a third-party demo site and may occasionally reset state or behave differently across sessions.
- **Assumption:** Calculations on the Checkout Overview page should accurately sum item prices and tax.
- **Note on Honesty:** Any test case not actually executed in the current test cycle is explicitly recorded as **`Not executed`**.

## 8. Deliverables

1. `test-plan.md` — This document
2. `test-cases.csv` & `test-cases.md` — Detailed test cases with exact observed results
3. `traceability-matrix.md` & `traceability-matrix.csv` — Requirements-to-test-case mapping
4. `bug-reports.md` — Verified defects only
5. `test-execution-summary.md` — Exact status totals and takeaways
