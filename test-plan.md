# Test plan - Sauce Demo purchase journey

Version 1.0 - 22 December 2026

## 1. Objective

Verify that a customer can log in, find a product, put it in the cart and complete an order, and find the defects that stop them. The checkout carries the money, so it gets the most attention.

## 2. Scope

In scope:

- Login: valid user, empty fields, wrong password, locked-out user
- Product list: contents, prices, sorting
- Cart: add, remove, contents and totals
- Checkout: customer information, order overview, order confirmation

Out of scope: payment processing (the demo uses a fixed test card and no real gateway), performance, security, accessibility, mobile layouts, and API testing (the demo publishes no API).

## 3. Environment

- Application: Sauce Demo, https://www.saucedemo.com
- Browser: Chrome, desktop viewport 1280x720
- Accounts: `standard_user`, `locked_out_user`, `problem_user`; password `secret_sauce`
- Test data: fictional customer, postal code 44519
- Date of execution: 22 December 2026

## 4. Approach

Exploratory pass over the purchase journey first, then scripted cases written from what the application actually does. Risk-based order: checkout, then login, then cart, then product list.

Every failure is reproduced a second time before it is written up, and the bug report records the exact text or value observed.

## 5. Entry and exit criteria

Entry: the site is reachable and the published accounts log in.

Exit: all 20 cases executed, every failure has a bug report with reproduction steps, and no blocker is left unexplained.

## 6. Risks

- **Seeded defects.** `problem_user` is a practice account with defects the vendor built in. Those findings say so in the report, so nobody mistakes them for defects on the normal journey.
- **Session state.** The cart survives within a session, so a case that expects an empty cart must start from a fresh login.
- **Tax rounding.** The site applies 8% tax. Totals are checked against the figures the site shows, not against a hand calculation that may round differently.
- **Shared demo data.** Other people use the site at the same time; prices and products can change between runs, so the values in the reports are the ones seen on the date above.

## 7. Deliverables

`test-cases.md`, `bug-reports.md`, `checklist.md`, and this plan.
