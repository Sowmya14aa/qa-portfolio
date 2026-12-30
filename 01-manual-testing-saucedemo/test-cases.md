# Manual Test Cases — SauceDemo

Spreadsheet-friendly version: [`test-cases.csv`](./test-cases.csv)

> Executed live in the built-in Chromium browser against `https://www.saucedemo.com`. Only genuinely observed outputs are recorded; unrun cases are marked **`Not executed`**.

| ID | Req | Module | Title | User | Expected Result | Actual Result | Status | Bug |
|---|---|---|---|---|---|---|---|---|
| `TC-SD-001` | `REQ-01` | Auth | Login page loads with form & demo hints | — | Title `Swag Labs`; form & hints visible | URL `https://www.saucedemo.com/`, title `Swag Labs`, fields & demo hints visible | **Passed** | — |
| `TC-SD-002` | `REQ-01` | Auth | Empty login submission | — | `Epic sadface: Username is required` | `Epic sadface: Username is required` | **Passed** | — |
| `TC-SD-003` | `REQ-01` | Auth | Username filled, password empty | `standard_user` | `Epic sadface: Password is required` | `Epic sadface: Password is required` | **Passed** | — |
| `TC-SD-004` | `REQ-01` | Auth | Invalid credentials | `invalid_user` | `Epic sadface: Username and password do not match any user in this service` | Exact match | **Passed** | — |
| `TC-SD-005` | `REQ-01` | Auth | Locked-out user login | `locked_out_user` | `Epic sadface: Sorry, this user has been locked out.` | Exact match | **Passed** | — |
| `TC-SD-006` | `REQ-01` | Auth | Direct access to `/inventory.html` logged out | — | Redirected to login with error message | Host returned HTTP 404, then SPA redirected to `/` showing `Epic sadface: You can only access '/inventory.html' when you are logged in.` | **Passed** | — |
| `TC-SD-007` | `REQ-01` | Auth | Valid login | `standard_user` | Redirected to `/inventory.html` | `/inventory.html` loaded with 6 products | **Passed** | — |
| `TC-SD-008` | `REQ-01` | Auth | Logout from menu | `standard_user` | Returned to login page | Returned to `https://www.saucedemo.com/`; form visible | **Passed** | — |
| `TC-SD-009` | `REQ-02` | Catalog | 6 products display with name, price, image | `standard_user` | 6 distinct products & images | 6 products (`$7.99`–`$49.99`) with distinct `src` (6th image lazy-loaded on scroll) | **Passed** | — |
| `TC-SD-010` | `REQ-02` | Catalog | Sort Name (A to Z) | `standard_user` | `Backpack` first, `T-Shirt (Red)` last | Exact A–Z order verified | **Passed** | — |
| `TC-SD-011` | `REQ-02` | Catalog | Sort Name (Z to A) | `standard_user` | `T-Shirt (Red)` first, `Backpack` last | Exact Z–A order verified | **Passed** | — |
| `TC-SD-012` | `REQ-02` | Catalog | Sort Price (low to high) | `standard_user` | `$7.99` first, `$49.99` last | Exact low–high order verified | **Passed** | — |
| `TC-SD-013` | `REQ-02` | Catalog | Sort Price (high to low) | `standard_user` | `$49.99` first, `$7.99` last | Exact high–low order verified | **Passed** | — |
| `TC-SD-014` | `REQ-03` | Detail | Open `Sauce Labs Backpack` detail page | `standard_user` | Matching title, `$29.99`, description | `/inventory-item.html?id=4`, title `Sauce Labs Backpack`, `$29.99`, description matched | **Passed** | — |
| `TC-SD-015` | `REQ-03` | Detail | `Back to products` button | `standard_user` | Returns to `/inventory.html` | Returned to `/inventory.html` | **Passed** | — |
| `TC-SD-016` | `REQ-04` | Cart | Add Backpack & Bike Light; inspect cart | `standard_user` | Badge `2`; both items in `/cart.html` | Badge `2`; Backpack (`$29.99`) & Bike Light (`$9.99`) in cart | **Passed** | — |
| `TC-SD-017` | `REQ-04` | Cart | Remove Bike Light on `/cart.html` | `standard_user` | Badge `1`; only Backpack remains | Badge `1`; only Backpack (`$29.99`) remained | **Passed** | — |
| `TC-SD-018` | `REQ-04` | Cart | `Continue Shopping` button | `standard_user` | Returns to `/inventory.html` | Not executed | **`Not executed`** | — |
| `TC-SD-019` | `REQ-05` | Checkout | Step 1 submit empty | `standard_user` | `Error: First Name is required` | Exact match | **Passed** | — |
| `TC-SD-020` | `REQ-05` | Checkout | Step 1 First Name only | `standard_user` | `Error: Last Name is required` | Exact match | **Passed** | — |
| `TC-SD-021` | `REQ-05` | Checkout | Step 1 First + Last Name only | `standard_user` | `Error: Postal Code is required` | Exact match | **Passed** | — |
| `TC-SD-022` | `REQ-05` | Checkout | Step 1 valid info | `standard_user` | Navigates to `/checkout-step-two.html` | Navigated to `/checkout-step-two.html` | **Passed** | — |
| `TC-SD-023` | `REQ-05` | Checkout | Step 2 total & tax calculation | `standard_user` | `$29.99` + `$2.40` = `$32.39` | `Item total: $29.99`, `Tax: $2.40`, `Total: $32.39` | **Passed** | — |
| `TC-SD-024` | `REQ-05` | Checkout | Finish order & Back Home | `standard_user` | Confirmation shown; badge cleared | `/checkout-complete.html` showed `Thank you for your order!`; Back Home cleared badge (`0`) | **Passed** | — |
| `TC-SD-025` | `REQ-05` | Checkout | Cancel on checkout step 1 & step 2 | `standard_user` | Returns to cart/inventory | Not executed | **`Not executed`** | — |
| `TC-SD-026` | `REQ-06` | Menu | Menu labels & `About` link `href` | `standard_user` | Valid labels & Sauce Labs link | `All Items`, `Dynamic Catalog`, `About`, `Logout`, `Reset App State`; `About` `href=https://saucelabs.com/` | **Passed** | — |
| `TC-SD-027` | `REQ-06` | Menu | `Reset App State` clears badge & button | `standard_user` | Badge cleared & button reverts to `Add to cart` | Badge cleared (`0`), but Backpack button stayed `Remove` | **Failed** | [`BUG-SD-001`](./bug-reports.md#bug-sd-001) |
| `TC-SD-028` | `REQ-07` | Problem User | Distinct product images load | `problem_user` | 6 distinct images | All 6 products used `/assets/sl-404-Cq1a9k9X.jpg` | **Failed** | [`BUG-SD-002`](./bug-reports.md#bug-sd-002) |
| `TC-SD-029` | `REQ-07` | Problem User | Sort Price (low to high) | `problem_user` | Reorders `$7.99` → `$49.99` | Order unchanged; Backpack (`$29.99`) stayed first | **Failed** | [`BUG-SD-003`](./bug-reports.md#bug-sd-003) |
| `TC-SD-030` | `REQ-07` | Problem User | Backpack title opens Backpack detail | `problem_user` | Opens `Sauce Labs Backpack` | Opened `/inventory-item.html?id=5` (`Sauce Labs Fleece Jacket`, `$49.99`) | **Failed** | [`BUG-SD-004`](./bug-reports.md#bug-sd-004) |
| `TC-SD-031` | `REQ-07` | Problem User | Add Bolt T-Shirt & Fleece Jacket | `problem_user` | Buttons toggle & badge updates | Neither button toggled; no badge appeared | **Failed** | [`BUG-SD-005`](./bug-reports.md#bug-sd-005) |
| `TC-SD-032` | `REQ-07` | Problem User | Checkout step 1 independent inputs | `problem_user` | Inputs keep own values & proceed | Last Name overwrote First Name (`firstName="User"`, `lastName=""`); blocked with `Error: Last Name is required` | **Failed** | [`BUG-SD-006`](./bug-reports.md#bug-sd-006) |
| `TC-SD-033` | `REQ-07` | Problem User | Remove Backpack from inventory | `problem_user` | Button reverts & badge clears | Button stayed `Remove`; badge stayed `1` | **Failed** | [`BUG-SD-007`](./bug-reports.md#bug-sd-007) |
| `TC-SD-034` | `REQ-08` | Extended | `performance_glitch_user` latency | `performance_glitch_user` | Document load delay | Not executed | **`Not executed`** | — |
| `TC-SD-035` | `REQ-08` | Extended | `visual_user` & `error_user` checks | `visual_user` / `error_user` | Document anomalies | Not executed | **`Not executed`** | — |
| `TC-SD-036` | `REQ-08` | Extended | Cross-browser (Firefox/Edge/Safari) | `standard_user` | Consistent behavior | Not executed | **`Not executed`** | — |
| `TC-SD-037` | `REQ-08` | Extended | Mobile viewport (`375×812`) | `standard_user` | No overflow/clipping | Not executed | **`Not executed`** | — |

## Raw Observation Notes (Verified)
- **Catalog under `standard_user` (6 items):**
  1. `Sauce Labs Backpack` — `$29.99` (`/assets/sauce-backpack-1200x1500-CjRW-Djj.jpg`)
  2. `Sauce Labs Bike Light` — `$9.99` (`/assets/bike-light-1200x1500-DxcZRFOA.jpg`)
  3. `Sauce Labs Bolt T-Shirt` — `$15.99` (`/assets/bolt-shirt-1200x1500-mR0ldpVS.jpg`)
  4. `Sauce Labs Fleece Jacket` — `$49.99` (`/assets/sauce-pullover-1200x1500-BfbI-PSd.jpg`)
  5. `Sauce Labs Onesie` — `$7.99` (`/assets/red-onesie-1200x1500-BrSuq0ic.jpg`)
  6. `Test.allTheThings() T-Shirt (Red)` — `$15.99` (`/assets/red-tatt-1200x1500-E-qp6aYf.jpg`, lazy-loaded on scroll)
- **Checkout confirmation body text:** `Your order has been dispatched, and will arrive just as fast as the pony can get there!`
