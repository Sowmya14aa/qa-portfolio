# Bug Reports — SauceDemo

> **Honesty Rule:** Every bug below was genuinely reproduced live on `https://www.saucedemo.com` in the built-in Chromium browser. Note that `BUG-SD-002` through `BUG-SD-007` occur under SauceDemo's intentionally buggy `problem_user` test account, while `BUG-SD-001` occurs even under `standard_user`.

| Bug ID | Summary | User | Severity | Priority | Test Case | Status |
|---|---|---|---|---|---|---|
| [`BUG-SD-001`](#bug-sd-001) | Reset App State clears cart badge but leaves `Remove` button stuck | `standard_user` | Medium | P3 | `TC-SD-027` | Open |
| [`BUG-SD-002`](#bug-sd-002) | All 6 product images display duplicate `sl-404` asset | `problem_user` | High | P2 | `TC-SD-028` | Open |
| [`BUG-SD-003`](#bug-sd-003) | Sort dropdown (`Price low to high`) does not reorder products | `problem_user` | High | P2 | `TC-SD-029` | Open |
| [`BUG-SD-004`](#bug-sd-004) | Clicking `Sauce Labs Backpack` opens `Sauce Labs Fleece Jacket` | `problem_user` | High | P2 | `TC-SD-030` | Open |
| [`BUG-SD-005`](#bug-sd-005) | Add to cart fails for `Bolt T-Shirt` and `Fleece Jacket` | `problem_user` | High | P2 | `TC-SD-031` | Open |
| [`BUG-SD-006`](#bug-sd-006) | Checkout Last Name input overwrites First Name, blocking checkout | `problem_user` | Critical | P1 | `TC-SD-032` | Open |
| [`BUG-SD-007`](#bug-sd-007) | Remove button on inventory fails to remove `Sauce Labs Backpack` | `problem_user` | High | P2 | `TC-SD-033` | Open |

---

<a id="bug-sd-001"></a>
### BUG-SD-001: Reset App State clears cart badge but leaves `Remove` button stuck
- **Environment:** `https://www.saucedemo.com/inventory.html` | Account: `standard_user` | Built-in Chromium
- **Severity / Priority:** Medium / P3
- **Linked Test Case:** `TC-SD-027`
- **Steps to Reproduce:**
  1. Log in as `standard_user`.
  2. On `/inventory.html`, click **Add to cart** on `Sauce Labs Backpack` (button changes to `Remove`, cart badge shows `1`).
  3. Open the sidebar menu and click **Reset App State**.
  4. Observe both the cart badge and the `Sauce Labs Backpack` button text.
- **Expected Result:** Cart badge disappears **and** the `Sauce Labs Backpack` button reverts to `Add to cart`.
- **Actual Result:** Cart badge dropped to `0`, **but** the `Sauce Labs Backpack` button remained `Remove`.
- **Impact:** UI state is out of sync with cart state; user has to refresh or click twice to re-add the item.

---

<a id="bug-sd-002"></a>
### BUG-SD-002: All 6 product images display duplicate `sl-404` asset
- **Environment:** `https://www.saucedemo.com/inventory.html` | Account: `problem_user` | Built-in Chromium
- **Severity / Priority:** High / P2
- **Linked Test Case:** `TC-SD-028`
- **Steps to Reproduce:**
  1. Log in as `problem_user`.
  2. Scroll through all 6 product cards on `/inventory.html`.
  3. Inspect each product image `src`.
- **Expected Result:** Each product displays its own unique product image.
- **Actual Result:** All 6 products used the identical image path `/assets/sl-404-Cq1a9k9X.jpg` (first image started as `""` before scroll, then populated to `/assets/sl-404-Cq1a9k9X.jpg`).

---

<a id="bug-sd-003"></a>
### BUG-SD-003: Sort dropdown (`Price low to high`) does not reorder products
- **Environment:** `https://www.saucedemo.com/inventory.html` | Account: `problem_user` | Built-in Chromium
- **Severity / Priority:** High / P2
- **Linked Test Case:** `TC-SD-029`
- **Steps to Reproduce:**
  1. Log in as `problem_user`.
  2. Select `Price (low to high)` (`lohi`) in the sort dropdown.
- **Expected Result:** Products reorder ascending by price starting with `Sauce Labs Onesie` (`$7.99`).
- **Actual Result:** Product order did not change; list remained in default order starting with `Sauce Labs Backpack` (`$29.99`).

---

<a id="bug-sd-004"></a>
### BUG-SD-004: Clicking `Sauce Labs Backpack` opens `Sauce Labs Fleece Jacket`
- **Environment:** `https://www.saucedemo.com/inventory.html` | Account: `problem_user` | Built-in Chromium
- **Severity / Priority:** High / P2
- **Linked Test Case:** `TC-SD-030`
- **Steps to Reproduce:**
  1. Log in as `problem_user`.
  2. Click the `Sauce Labs Backpack` product title link.
- **Expected Result:** Detail page opens for `Sauce Labs Backpack` (`$29.99`, `id=4`).
- **Actual Result:** Browser navigated to `https://www.saucedemo.com/inventory-item.html?id=5`, showing `Sauce Labs Fleece Jacket` (`$49.99`).

---

<a id="bug-sd-005"></a>
### BUG-SD-005: Add to cart fails for `Bolt T-Shirt` and `Fleece Jacket`
- **Environment:** `https://www.saucedemo.com/inventory.html` | Account: `problem_user` | Built-in Chromium
- **Severity / Priority:** High / P2
- **Linked Test Case:** `TC-SD-031`
- **Steps to Reproduce:**
  1. Log in as `problem_user`.
  2. Click **Add to cart** on `Sauce Labs Bolt T-Shirt`.
  3. Click **Add to cart** on `Sauce Labs Fleece Jacket`.
- **Expected Result:** Both buttons toggle to `Remove` and the cart badge updates to `2`.
- **Actual Result:** Neither button changed to `Remove` (both remained `Add to cart`) and no cart badge appeared.

---

<a id="bug-sd-006"></a>
### BUG-SD-006: Checkout Last Name input overwrites First Name, blocking checkout
- **Environment:** `https://www.saucedemo.com/checkout-step-one.html` | Account: `problem_user` | Built-in Chromium
- **Severity / Priority:** Critical / P1
- **Linked Test Case:** `TC-SD-032`
- **Steps to Reproduce:**
  1. Log in as `problem_user`, go to `/cart.html`, and click **Checkout**.
  2. Type `Test` into **First Name**, `User` into **Last Name**, and `500001` into **Postal Code**.
  3. Inspect input values and click **Continue**.
- **Expected Result:** Fields retain `Test`, `User`, and `500001`, and user proceeds to `/checkout-step-two.html`.
- **Actual Result:** Before clicking Continue, `firstName` contained `"User"`, `lastName` was `""` (empty), and `postalCode` was `"500001"`. Clicking Continue displayed `Error: Last Name is required` and kept the user on `/checkout-step-one.html`.
- **Impact:** Completely blocks order completion for `problem_user`.

---

<a id="bug-sd-007"></a>
### BUG-SD-007: Remove button on inventory fails to remove `Sauce Labs Backpack`
- **Environment:** `https://www.saucedemo.com/inventory.html` | Account: `problem_user` | Built-in Chromium
- **Severity / Priority:** High / P2
- **Linked Test Case:** `TC-SD-033`
- **Steps to Reproduce:**
  1. Log in as `problem_user`.
  2. Add `Sauce Labs Backpack` to cart (button becomes `Remove`, cart badge shows `1`).
  3. Click the **Remove** button on `Sauce Labs Backpack` on `/inventory.html`.
- **Expected Result:** Button reverts to `Add to cart` and cart badge disappears.
- **Actual Result:** Button remained `Remove` and cart badge remained `1`.

---

## Informational Observations (Not Logged as Bugs)
- On `standard_user`, the 6th product image (`Test.allTheThings() T-Shirt (Red)`) uses lazy loading (`src` is `""` until scrolled into view), then loads normally.
- Navigating directly to `https://www.saucedemo.com/inventory.html` while logged out returned HTTP `404` from the static host before the SPA redirected to `/` with the access-denied error message (`Epic sadface: You can only access '/inventory.html' when you are logged in.`).
