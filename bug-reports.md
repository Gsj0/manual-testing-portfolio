# Bug reports: Swag Labs

Seven defects, all found and reproduced in a single manual session on 12 December 2026 against https://www.saucedemo.com. Password for every account is `secret_sauce`.

Severity is the damage to the user or the business if the defect ships. Priority is how soon it should be fixed. The two do not always match, and where they differ the reasoning is in the report.

| ID | Title | Severity | Priority | Account |
| --- | --- | --- | --- | --- |
| BUG-001 | Last Name field rejects typed input | High | High | `error_user` |
| BUG-002 | Checkout continues with an empty Last Name | High | High | `error_user` |
| BUG-003 | Finish button does not place the order | High | High | `error_user` |
| BUG-004 | Every product image shows the same placeholder photo | Medium | Medium | `problem_user` |
| BUG-005 | Sort by price does not reorder the grid | Medium | Medium | `problem_user` |
| BUG-006 | Displayed prices differ from the catalogue for every product | High | High | `visual_user` |
| BUG-007 | Cart contents survive logout and appear in another account | Low | Medium | any account after a previous session |

---

## BUG-001: Last Name field rejects typed input

**Severity:** High · **Priority:** High · **Status:** Open · **Account:** `error_user`

**Environment:** Chrome, desktop, 1280 x 720, 12 December 2026.

**Preconditions:** Logged in as `error_user`, at least one product in the cart.

**Steps to reproduce:**

1. Go to `/cart.html` and click **Checkout**.
2. On `/checkout-step-one.html`, click the **First Name** field and type `Usif`.
3. Click the **Last Name** field and type `Zac`.
4. Read the field, or run `document.querySelector('#last-name').value` in the console.

**Expected:** The Last Name field holds `Zac`, the same way the First Name field holds `Usif`.

**Actual:** The Last Name field stays empty. First Name and Zip/Postal Code in the same form accept their values normally, so the form itself is live. The field is not `disabled` and not `readonly`; it simply never takes the text.

**Evidence:** DOM read of the form after typing in all three fields:

```
first-name=[Usif] disabled=false readonly=false
last-name=[] disabled=false readonly=false
postal-code=[12511] disabled=false readonly=false
```

**Impact:** A customer cannot supply their last name, so any downstream step that needs it gets a blank. On a real storefront this is a hard stop at the most expensive point of the funnel.

**Notes:** The field looks normal and takes focus, which is why this one is easy to miss in a visual pass. It only shows up when the value is read back.

---

## BUG-002: Checkout continues with an empty Last Name

**Severity:** High · **Priority:** High · **Status:** Open · **Account:** `error_user`

**Environment:** Chrome, desktop, 1280 x 720, 12 December 2026.

**Preconditions:** Logged in as `error_user`, at least one product in the cart, at `/checkout-step-one.html`.

**Steps to reproduce:**

1. Fill First Name and Zip/Postal Code. Leave Last Name empty (see BUG-001, the field will not take text).
2. Click **Continue**.

**Expected:** The form blocks with a message naming the missing Last Name, exactly as it does for a missing First Name or a missing Postal Code.

**Actual:** The page advances to `/checkout-step-two.html` and shows the order overview with the Last Name empty.

**Evidence:** The same form blocks correctly for the other two fields. Empty submission returns "Error: First Name is required"; with only the postal code missing it returns "Error: Postal Code is required". Neither message appears when only the Last Name is missing.

**Impact:** Required-field validation is inconsistent, and an order can reach the review step without the data the field was made mandatory for.

**Notes:** Reported separately from BUG-001 because the two can be fixed independently. Fixing the input would hide this one, but the validation gap would still be there for any other path into the form.

---

## BUG-003: Finish button does not place the order

**Severity:** High · **Priority:** High · **Status:** Open · **Account:** `error_user`

**Environment:** Chrome, desktop, 1280 x 720, 12 December 2026.

**Preconditions:** Logged in as `error_user`, one product in the cart, at `/checkout-step-two.html`.

**Steps to reproduce:**

1. Complete the checkout form and reach the order overview.
2. Click **Finish**.

**Expected:** The order is placed and `/checkout-complete.html` shows the confirmation, as it does for `standard_user`.

**Actual:** Nothing happens. The browser stays on `/checkout-step-two.html` with the same item, the same totals ($29.99 item, $2.40 tax, $32.39 total) and the same Finish button.

**Evidence:** Clicking Finish twice left the URL and the page content unchanged. The same click under `standard_user` reached the confirmation page in one attempt.

**Impact:** The customer cannot complete a purchase. No error is shown, so they are left guessing whether the click registered.

**Notes:** The button is present and clickable, so this is not a missing control. A user report would probably read "the order button is broken".

---

## BUG-004: Every product image shows the same placeholder photo

**Severity:** Medium · **Priority:** Medium · **Status:** Open · **Account:** `problem_user`

**Environment:** Chrome, desktop, 1280 x 720, 12 December 2026.

**Preconditions:** Logged in as `problem_user`, on `/inventory.html`.

**Steps to reproduce:**

1. Log in as `problem_user`.
2. Look at the product grid.

**Expected:** Six products, six different images that match the product names.

**Actual:** All six tiles show the same photograph of a dog, while the alt text and the product names stay correct.

**Evidence:** Source attribute of every product image:

```
Sauce Labs Backpack            /assets/sl-404-Cq1a9k9X.jpg
Sauce Labs Bike Light          /assets/sl-404-Cq1a9k9X.jpg
Sauce Labs Bolt T-Shirt        /assets/sl-404-Cq1a9k9X.jpg
Sauce Labs Fleece Jacket       /assets/sl-404-Cq1a9k9X.jpg
Sauce Labs Onesie              /assets/sl-404-Cq1a9k9X.jpg
Test.allTheThings() T-Shirt    /assets/sl-404-Cq1a9k9X.jpg
```

**Impact:** The customer cannot tell products apart by sight. Names and prices are still readable, so the grid stays usable, which is why this is Medium rather than High.

**Notes:** The images are not broken. They load, they just all load the same file. A test that only checks "image present" would pass this.

---

## BUG-005: Sort by price does not reorder the grid

**Severity:** Medium · **Priority:** Medium · **Status:** Open · **Account:** `problem_user`

**Environment:** Chrome, desktop, 1280 x 720, 12 December 2026.

**Preconditions:** Logged in as `problem_user`, on `/inventory.html`.

**Steps to reproduce:**

1. Open the sort dropdown and choose **Price (low to high)**.
2. Read the order of the products.

**Expected:** Cheapest first: $7.99, $9.99, $15.99, $15.99, $29.99, $49.99.

**Actual:** The dropdown shows "Price (low to high)" but the grid keeps the default A to Z order and the prices run $29.99, $9.99, $15.99, $49.99, $7.99, $15.99.

**Evidence:** The same selection under `standard_user` returns the correct ascending order, so the control and the data are both fine and the defect is specific to this account.

**Impact:** The control reports a state the page does not reflect. A customer sorting to compare prices gets a misleading list and no indication that nothing happened.

**Notes:** Worth a regression check on the dropdown state itself: it keeps the chosen label, so the only signal that sorting failed is the order of the tiles.

---

## BUG-006: Displayed prices differ from the catalogue for every product

**Severity:** High · **Priority:** High · **Status:** Open · **Account:** `visual_user`

**Environment:** Chrome, desktop, 1280 x 720, 12 December 2026. One browser session, accounts switched by logging out and back in.

**Preconditions:** On `/inventory.html`.

**Steps to reproduce:**

1. Log in as `standard_user` and note the six prices.
2. Log out, log in as `visual_user`.
3. Compare the prices on the same six products.

**Expected:** Identical prices, because the catalogue is the same.

**Actual:** Every price is different:

| Product | `standard_user` | `visual_user` |
| --- | --- | --- |
| Sauce Labs Backpack | $29.99 | $5.93 |
| Sauce Labs Bike Light | $9.99 | $32.21 |
| Sauce Labs Bolt T-Shirt | $15.99 | $56.68 |
| Sauce Labs Fleece Jacket | $49.99 | $23.11 |
| Sauce Labs Onesie | $7.99 | $87.87 |
| Test.allTheThings() T-Shirt (Red) | $15.99 | $23.02 |

`problem_user` showed the same prices as `standard_user` in the same session, so the difference is tied to the account and not to the session.

**Evidence:** Read from the DOM (`.inventory_item_price`) and confirmed in a screenshot of the `visual_user` grid.

**Impact:** Prices are the number a customer decides on. A price that differs by account is a trust and a compliance problem, and if the same figure is used at checkout the customer is charged something other than the catalogue price.

**Notes:** I did not complete a purchase under `visual_user`, so I cannot say which price the order total would use. That is the next check for whoever picks this up.

---

## BUG-007: Cart contents survive logout and appear in another account

**Severity:** Low · **Priority:** Medium · **Status:** Open · **Account:** any account, in a browser that held a cart before

**Environment:** Chrome, desktop, 1280 x 720, 12 December 2026.

**Preconditions:** A previous session in the same browser left one item in the cart.

**Steps to reproduce:**

1. Add a product as `standard_user`, then log out.
2. Log in as `visual_user`.

**Expected:** A new session starts with an empty cart.

**Actual:** The cart badge reads "1" immediately after login and the product from the earlier session is in the cart with a Remove button. The same happened on the next login as `error_user`.

**Evidence:** Badge text and the product's button state read straight after login, before any interaction with the grid.

**Impact:** Users on a shared or borrowed device can see and check out someone else's basket. On a single-user device it is confusing rather than harmful, which is why this is Low severity. Priority is Medium because the fix is about session handling, not cosmetics.

**Notes:** The cart appears to live in browser storage rather than on the account. That is a reasonable design for a guest cart, but it needs to be cleared or scoped on login.
