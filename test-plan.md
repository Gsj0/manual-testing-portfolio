# Test plan: Swag Labs demo storefront

## 1. Purpose

Document a manual test pass over the Swag Labs shopping and checkout journey, so that the coverage, the reasoning behind the cases, and the defects found can be reviewed by someone who was not in the session.

## 2. Target

| Item | Detail |
| --- | --- |
| Application | Swag Labs (Sauce Labs demo storefront) |
| URL | https://www.saucedemo.com |
| Type | Public practice site, single-page front end with client-side cart |
| Accounts | `standard_user`, `locked_out_user`, `problem_user`, `performance_glitch_user`, `error_user`, `visual_user` |
| Credentials | All accounts share the password `secret_sauce`, published on the login page |

The accounts are the point of the exercise. Each one is meant to behave a little differently, so a defect found on one account is not automatically a defect on another. Every case below records the account it ran under.

## 3. Scope

In scope:

- Login and access control, including rejection paths.
- Product catalogue: rendering, default order, sorting by price.
- Cart: adding, removing, badge count, contents carried between sessions.
- Checkout: field validation, order overview, totals, order placement.
- Consistency of product data across accounts.

Out of scope for this pass:

- `performance_glitch_user` and load or timing behaviour. Judging "slow" needs a baseline and repeat runs, which a single manual session cannot give.
- Accessibility conformance. Inspecting the accessibility tree is not the same as testing against WCAG.
- Mobile and tablet viewports. The session ran in a single desktop viewport.
- Security testing beyond the two login rejection paths listed.
- Payment. The site has no real payment step; the order confirmation is generated locally.

## 4. Test approach

Risk-based manual testing, in the order a first-time visitor would meet the product: log in, browse, add to cart, check out. Each area got positive cases (the happy path works) and negative cases (the product refuses bad input), plus one comparison case per account-specific behaviour found along the way.

Techniques used:

- **Equivalence partitioning** on login: valid account, locked account, wrong password.
- **Boundary and negative testing** on the checkout form: empty submission, one required field missing, complete submission.
- **Data verification** on totals: item prices were added up by hand and compared with the figures the page rendered.
- **Cross-account comparison**: the same screen was loaded under different accounts and the rendered values compared, which is how BUG-006 and BUG-007 were found.

Evidence for each case is the text the page rendered, the DOM values behind it, and screenshots where the defect is visual.

## 5. Environment

| Item | Detail |
| --- | --- |
| Browser | Chrome, desktop, remote session |
| Viewport | 1280 x 720 |
| Date of session | 12 December 2026 |
| Test data | Fictional: `Usif` / `Zac` / `12511`, used only in the checkout form |

## 6. Entry and exit criteria

Entry: the site loads and the login page renders with the account list.

Exit: every planned case has an executed result; every failure has a defect report with reproduction steps; anything not covered is written down as a gap rather than left implied.

Both were met. Twenty cases were executed, seven failed, all seven are reported, and the gaps are listed in the exploratory charter.

## 7. Risks and assumptions

- The application is a practice site with deliberate defects. A failure here is expected behaviour for the product, and the tester's job is to describe it precisely, not to be surprised by it.
- The cart lives in browser storage, so state carries between accounts in one browser. That is what makes BUG-007 observable, and it also means each case that depends on an empty cart has to start from a clean state.
- Product prices and copy can change without notice on a demo site, so the exact figures in this plan are dated to the session above.

## 8. Deliverables

- `test-cases.md`: the executed suite with expected and actual results.
- `bug-reports.md`: seven defect reports with severity, priority, steps and evidence.
- `exploratory-charter.md`: the charter, what the session covered, and what it did not.
