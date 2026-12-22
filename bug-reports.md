# Bug reports - Sauce Demo

Five defects found in the run of 22 December 2026. Each was reproduced twice. BUG-001 to BUG-003 are on `problem_user`, one of the practice accounts Sauce Demo publishes with defects built in; BUG-004 and BUG-005 are on the normal journey.

---

## BUG-001 - Every product shows the same placeholder image

**Severity:** Medium **Priority:** Medium **Account:** `problem_user` **Status:** Open

**Steps**

1. Log in as `problem_user`.
2. Open the product list.
3. Compare the image of each of the six products.

**Expected:** each product shows its own photograph, as it does for `standard_user`.

**Actual:** all six images are the same file, `/assets/sl-404-Cq1a9k9X.jpg`, the site's 404 placeholder. Every product looks identical, so a customer cannot tell them apart by picture.

**Evidence:** the `src` of all six product images is the same path, and each renders at the same size.

---

## BUG-002 - The sort dropdown does not sort

**Severity:** High **Priority:** High **Account:** `problem_user` **Status:** Open

**Steps**

1. Log in as `problem_user`.
2. On the product list, choose `Price (low to high)` from the sort dropdown.
3. Repeat with `Price (high to low)`.

**Expected:** the list reorders by price and the dropdown keeps the chosen option.

**Actual:** the dropdown snaps back to `Name (A to Z)` and the list stays alphabetical; Sauce Labs Backpack (29.99) stays first instead of the 7.99 Onesie. Reproduced with both price options, on a fresh login.

**Impact:** a customer who wants the cheapest item has to read every price.

---

## BUG-003 - The Last Name field in checkout does not accept input

**Severity:** High **Priority:** High **Account:** `problem_user` **Status:** Open

**Steps**

1. Log in as `problem_user` and add any product to the cart.
2. Open the cart and click `Checkout`.
3. Type `Nasser` in First Name.
4. Click into Last Name and type `Youssef`.

**Expected:** Last Name shows `Youssef` and First Name stays `Nasser`.

**Actual:** Last Name stays empty and the typed characters land in First Name - after typing `Youssef` the first name field held `f` and the last name field was blank. The form cannot be completed correctly, so the order cannot be finished.

**Impact:** blocks checkout for this account.

---

## BUG-004 - Checkout accepts a first name made of spaces

**Severity:** Low **Priority:** Medium **Account:** `standard_user` **Status:** Open

**Steps**

1. Log in as `standard_user` and add any product to the cart.
2. Open the cart and click `Checkout`.
3. First Name = three spaces, Last Name = `Youssef`, Zip = `44519`.
4. Click `Continue`.

**Expected:** a validation error, the same as leaving the field empty: `Error: First Name is required`.

**Actual:** the form accepts it and moves to `Checkout: Overview` with a blank customer name on the order.

**Note:** the value is not trimmed before the required-field check. An empty string is caught (TC-13), a string of spaces is not.

---

## BUG-005 - Checkout accepts letters and symbols as a postal code

**Severity:** Low **Priority:** Medium **Account:** `standard_user` **Status:** Open

**Steps**

1. Log in as `standard_user` and add any product to the cart.
2. Open the cart and click `Checkout`.
3. First Name = `Nasser`, Last Name = `Youssef`, Zip = `abc-xyz`.
4. Click `Continue`.

**Expected:** the field rejects a value that cannot be a postal code, or states the accepted format.

**Actual:** the value is accepted and the order moves to the overview.

**Note:** no format validation exists on the field; only the empty check does.
