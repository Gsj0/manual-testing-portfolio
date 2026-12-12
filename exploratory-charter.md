# Exploratory testing charter: Swag Labs

## Charter

**Explore** the login, catalogue, cart and checkout of Swag Labs **with** the six published test accounts, driving the same journey under each one **to discover** places where an account behaves differently from the rest, and to find where validation or state handling breaks.

**Timebox:** 45 minutes. The session ran inside it, about 25 minutes of hands-on work.

**Areas:** login, product grid, sorting, cart, checkout form, order overview, order confirmation.

**Heuristics used:**

- *Follow the money*: prices, totals and tax are where a defect costs real trust, so every number was read and checked by hand.
- *Same screen, different account*: load the identical page under two accounts and compare. This is how the price defect and the cart defect turned up.
- *Read the value, not the label*: a dropdown that says "Price (low to high)" is not a sorted list, and an image that loads is not the right image. DOM reads settled both.
- *Break the required fields*: submit empty, then submit with one field missing, one field at a time.

## Session notes

Order of work, with what each step turned up.

1. **Login page.** Read the published account list. Logged in as `standard_user` (works), `locked_out_user` (blocked with a clear message), then `standard_user` with a wrong password (blocked with a generic message). No defects; the rejection paths are honest and specific.
2. **Product grid as `standard_user`.** Six products, prices readable, default order A to Z. Sorted by price low to high and confirmed the order was truly ascending.
3. **Cart as `standard_user`.** Added two products, checked the badge, opened the cart, removed a line, watched the badge follow. All correct.
4. **Checkout as `standard_user`.** Submitted empty (blocked), submitted without a postal code (blocked), completed the form, checked the totals by hand, finished the order, saw the confirmation. All correct.
5. **Switched to `problem_user`.** The grid looked normal at a glance. Reading the image sources showed all six tiles pointing at one placeholder file. Choosing a price sort changed the dropdown and left the grid in A to Z order.
6. **Switched to `visual_user`.** The grid rendered, but the prices were not the prices from step 2. Compared all six against the `standard_user` figures and confirmed the difference in the DOM. Also noticed the cart badge already read "1" on a fresh login.
7. **Switched to `error_user`.** Drove the checkout again. The Last Name field would not take text, the form still advanced, and Finish did nothing.

## What the session covered

| Area | Depth |
| --- | --- |
| Login success and rejection | All three paths, three accounts |
| Product grid rendering | Two accounts, full grid, DOM inspection |
| Sorting | Price low to high on two accounts |
| Cart | Add, remove, badge, contents across sessions |
| Checkout validation | Three variants on two accounts |
| Order totals | One full order, arithmetic verified |
| Order placement | Two accounts, success and failure |

## What it did not cover

Written down rather than left implied:

- **`performance_glitch_user`.** Not tested at all. Judging slowness needs a baseline and repeat runs.
- **Other sort options.** Name Z to A and Price high to low were seen in the dropdown but never exercised.
- **Product detail pages.** The grid was tested; the individual product pages behind each tile were not opened.
- **Remove from the cart on the inventory grid.** Only the cart page's Remove was tested.
- **Cancel buttons.** Cancel on the checkout form and on the overview was never clicked, so the back-out path is untested.
- **Mobile and tablet viewports.** One desktop viewport only.
- **Accessibility.** The accessibility tree was used as a tool to drive the page, which is not the same as testing against WCAG.
- **Session expiry, deep links and browser back.** Not exercised.
- **Which price a `visual_user` order would charge.** The catalogue mismatch is reported; the order total under that account was not checked.

## Next session

Charter for a follow-up: *Explore how Swag Labs handles a cart and an order across accounts and sessions, with rapid logout and login, to discover where state leaks between users.* The first three checks would be the order total under `visual_user`, a second price sort option under `problem_user`, and Cancel from each checkout step.
