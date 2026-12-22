# QA testing portfolio - Sauce Demo

![manual](https://img.shields.io/badge/manual_testing-0D1117?style=flat-square) ![cases](https://img.shields.io/badge/test_cases-20-0D1117?style=flat-square) ![defects](https://img.shields.io/badge/defects-5-0D1117?style=flat-square) ![Jira](https://img.shields.io/badge/Jira-0D1117?style=flat-square&logo=jira&logoColor=00E5FF)

A complete manual test cycle I ran on [Sauce Demo](https://www.saucedemo.com), the public demo shop Sauce Labs publishes for practising testing. It covers login, the product list, sorting, the cart and the whole checkout journey.

| Document | What it holds |
| --- | --- |
| [test-plan.md](test-plan.md) | Objective, scope, environment, approach, risks, entry and exit criteria |
| [test-cases.md](test-cases.md) | 20 test cases with steps, expected results and status |
| [bug-reports.md](bug-reports.md) | 5 defects with severity, priority and reproduction steps |
| [checklist.md](checklist.md) | Smoke checklist for the purchase journey |

## Result

20 test cases executed, 15 passed, 5 failed. Each failure is written up in `bug-reports.md` with steps anyone can follow.

| Area | Cases | Pass | Fail |
| --- | --- | --- | --- |
| Login | 5 | 5 | 0 |
| Product list and sorting | 4 | 3 | 1 |
| Cart | 3 | 3 | 0 |
| Checkout | 5 | 3 | 2 |
| Problem account | 3 | 1 | 2 |

## Environment

- Site: https://www.saucedemo.com, Chrome, desktop 1280x720
- Test run: 22 December 2026
- Accounts: `standard_user`, `locked_out_user` and `problem_user`, password `secret_sauce`

Sauce Demo publishes six practice accounts. `problem_user` is one of them and carries defects the vendor built in on purpose. The two defects found on `standard_user` are on the normal journey, and they are the ones worth reading first.
