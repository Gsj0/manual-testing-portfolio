# Manual testing portfolio: Swag Labs

Manual testing work against [Swag Labs](https://www.saucedemo.com), the public demo storefront Sauce Labs publishes for QA practice. The site ships six test accounts that each reproduce a different class of defect, which makes it a realistic target: the same journey behaves correctly for one account and fails for another.

Everything here comes from a test session I ran against the live site on 12 December 2026. Twenty test cases were executed, thirteen passed and seven failed. Every failure is documented with the steps that reproduce it and the exact text or values the page showed.

## Contents

| File | What it holds |
| --- | --- |
| [test-plan.md](test-plan.md) | Scope, approach, environment, entry and exit criteria, risks |
| [test-cases.md](test-cases.md) | 20 executed test cases with expected vs actual results |
| [bug-reports.md](bug-reports.md) | 7 defect reports with severity, priority, steps and evidence |
| [exploratory-charter.md](exploratory-charter.md) | Timeboxed charter, session notes, coverage and gaps |

## Results at a glance

| Area | Cases run | Passed | Failed |
| --- | --- | --- | --- |
| Login and access control | 3 | 3 | 0 |
| Product catalogue and sorting | 5 | 3 | 2 |
| Cart | 4 | 3 | 1 |
| Checkout and order placement | 7 | 4 | 3 |
| Cross-account consistency | 1 | 0 | 1 |
| **Total** | **20** | **13** | **7** |

## Defects found

| ID | Title | Severity | Account |
| --- | --- | --- | --- |
| BUG-001 | Last Name field rejects typed input | High | `error_user` |
| BUG-002 | Checkout continues with an empty Last Name | High | `error_user` |
| BUG-003 | Finish button does not place the order | High | `error_user` |
| BUG-004 | Every product image shows the same placeholder photo | Medium | `problem_user` |
| BUG-005 | Sort by price does not reorder the grid | Medium | `problem_user` |
| BUG-006 | Displayed prices differ from the catalogue for every product | High | `visual_user` |
| BUG-007 | Cart contents survive logout and appear in another account | Low | `visual_user`, `error_user` |

## How to reproduce

1. Open https://www.saucedemo.com in any modern browser.
2. Log in with one of the accounts listed on the login page. The password for all of them is `secret_sauce`.
3. Follow the steps in the relevant bug report.

No setup, account creation or payment details are needed. The site is a sandbox; nothing on it is a real order.

## About the target

Swag Labs is a practice application. Several of the defects documented here are deliberate: the accounts are named after the behaviour they reproduce (`problem_user`, `error_user`, `visual_user`, `performance_glitch_user`). The work in this repository is about finding them the way a tester would find defects in an unfamiliar product, and writing them up so an engineer can act on the report without asking questions.

## Tools used

Chrome through a remote browser session, plus direct DOM inspection for values the accessibility tree does not expose (image sources, input values, computed element positions). No automated framework and no scripted assertions: every result below was read off the page.

## Links

- Repository: https://github.com/Gsj0/manual-testing-portfolio
- More writing: https://dev.to/usifz
- X: https://x.com/usifZcs
- Tags: #QA #ManualTesting #SoftwareTesting #BugReports
