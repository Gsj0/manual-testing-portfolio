# Test cases: Swag Labs

Twenty cases, executed 12 December 2026 against https://www.saucedemo.com. Every row records what the page actually showed, not what it should show. Result column: **Pass**, **Fail**, or the defect ID.

## Login and access control

| ID | Account | Case | Expected | Actual | Result |
| --- | --- | --- | --- | --- | --- |
| TC-01 | `standard_user` | Log in with valid credentials | Inventory page loads with the product grid and an empty cart | Redirected to `/inventory.html`, header reads "Swag Labs", cart button reads "Cart, empty" | Pass |
| TC-02 | `locked_out_user` | Log in with a locked account | Login rejected with a message that names the lock, user stays on the login page | Stayed on `/`, alert: "Epic sadface: Sorry, this user has been locked out." | Pass |
| TC-03 | `standard_user` | Log in with a wrong password | Login rejected with a generic credentials message | Stayed on `/`, alert: "Epic sadface: Username and password do not match any user in this service" | Pass |

## Product catalogue and sorting

| ID | Account | Case | Expected | Actual | Result |
| --- | --- | --- | --- | --- | --- |
| TC-04 | `standard_user` | Inventory lists every product with image, name, description and price | Six products, each complete | Six products: Backpack $29.99, Bike Light $9.99, Bolt T-Shirt $15.99, Fleece Jacket $49.99, Onesie $7.99, Test.allTheThings() T-Shirt (Red) $15.99 | Pass |
| TC-05 | `standard_user` | Default sort order | Name (A to Z) | Select reads "Name (A to Z)" and the grid runs Backpack, Bike Light, Bolt T-Shirt, Fleece Jacket, Onesie, Test.allTheThings() | Pass |
| TC-06 | `standard_user` | Sort by Price (low to high) | Grid reorders cheapest first | $7.99, $9.99, $15.99, $15.99, $29.99, $49.99 | Pass |
| TC-07 | `problem_user` | Each product shows its own image | Six different images, one per product | All six `<img>` elements point at the same file, `/assets/sl-404-Cq1a9k9X.jpg`, and render the same placeholder photo | **Fail**, BUG-004 |
| TC-08 | `problem_user` | Sort by Price (low to high) | Grid reorders cheapest first | Select shows "Price (low to high)" but the grid stays in A to Z order: $29.99, $9.99, $15.99, $49.99, $7.99, $15.99 | **Fail**, BUG-005 |

## Cart

| ID | Account | Case | Expected | Actual | Result |
| --- | --- | --- | --- | --- | --- |
| TC-09 | `standard_user` | Add two products from the grid | Badge counts 2, each added product's button changes to Remove | Badge "2", both buttons read "Remove" | Pass |
| TC-10 | `standard_user` | Open the cart | One line per product, quantity, name, description, price, Remove button, Checkout button | All present, quantity 1 on each line, prices $7.99 and $9.99 | Pass |
| TC-11 | `standard_user` | Remove a line from the cart | Line disappears, badge matches what is left | Selected line removed, remaining line still shown with its price, badge reads 1 | Pass |
| TC-12 | `visual_user` | A fresh login starts with an empty cart | Cart badge absent, no Remove buttons on the grid | Badge reads "1", the Backpack shows a Remove button, and the cart already holds that item | **Fail**, BUG-007 |

## Checkout and order placement

| ID | Account | Case | Expected | Actual | Result |
| --- | --- | --- | --- | --- | --- |
| TC-13 | `standard_user` | Continue with every checkout field empty | Blocked with a First Name message | Stayed on `/checkout-step-one.html`, "Error: First Name is required" | Pass |
| TC-14 | `standard_user` | Continue with first and last name, postal code empty | Blocked with a Postal Code message | Stayed on step one, "Error: Postal Code is required" | Pass |
| TC-15 | `standard_user` | Order overview totals | Item total equals the sum of the lines, tax and total add up | Two lines at $7.99 and $9.99, item total $17.98, tax $1.44, total $19.42. Sum and 8% tax both check out | Pass |
| TC-16 | `standard_user` | Finish the order | Confirmation page, cart emptied | `/checkout-complete.html`, "Thank you for your order!" | Pass |
| TC-17 | `error_user` | Type a last name in the checkout form | Field holds the text | `#last-name` value stays empty after typing, while `#first-name` and `#postal-code` in the same form accept their values. Field is neither disabled nor read-only | **Fail**, BUG-001 |
| TC-18 | `error_user` | Continue with an empty Last Name | Blocked, as in TC-13 and TC-14 | Proceeded to `/checkout-step-two.html` with the Last Name empty | **Fail**, BUG-002 |
| TC-19 | `error_user` | Finish the order from the overview | Confirmation page | Stays on `/checkout-step-two.html`, no confirmation, order not placed | **Fail**, BUG-003 |

## Cross-account consistency

| ID | Account | Case | Expected | Actual | Result |
| --- | --- | --- | --- | --- | --- |
| TC-20 | `standard_user` vs `visual_user` | The same product shows the same price in every account | Identical catalogue prices | Backpack $29.99 vs $5.93, Bike Light $9.99 vs $32.21, Bolt T-Shirt $15.99 vs $56.68, Fleece Jacket $49.99 vs $23.11, Onesie $7.99 vs $87.87, Red T-Shirt $15.99 vs $23.02 | **Fail**, BUG-006 |

## Notes on execution

- Each case started from the login page and a fresh navigation, so a failure cannot be blamed on a stale page.
- TC-07 and TC-08 were read from the DOM rather than the rendered text, because identical placeholder images and an unchanged order both look plausible in a screenshot.
- TC-17 was confirmed twice: the fill attempt reported the field reading back empty, and a DOM read of all inputs on the form showed `last-name=[]` next to `first-name=[Usif]` and `postal-code=[12511]`.
- TC-15 arithmetic: 7.99 + 9.99 = 17.98; 17.98 x 0.08 = 1.4384, displayed as 1.44; 17.98 + 1.44 = 19.42. All three figures match the page.
