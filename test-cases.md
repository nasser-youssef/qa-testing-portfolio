# Test cases - Sauce Demo

Executed 22 December 2026 on Chrome, desktop 1280x720. All cases start from a fresh login unless stated.

| ID | Area | Title | Steps | Expected result | Priority | Status |
| --- | --- | --- | --- | --- | --- | --- |
| TC-01 | Login | Valid login | Enter `standard_user` / `secret_sauce`, click Login | Lands on the product list with 6 products | High | Pass |
| TC-02 | Login | Empty username | Leave both fields empty, click Login | `Epic sadface: Username is required` | High | Pass |
| TC-03 | Login | Empty password | Enter `standard_user`, leave password empty, click Login | `Epic sadface: Password is required` | High | Pass |
| TC-04 | Login | Wrong password | Enter `standard_user` / `wrong_pass`, click Login | `Epic sadface: Username and password do not match any user in this service` | High | Pass |
| TC-05 | Login | Locked-out user | Enter `locked_out_user` / `secret_sauce`, click Login | `Epic sadface: Sorry, this user has been locked out.` | Medium | Pass |
| TC-06 | Product list | Contents of the list | Open the product list | 6 products, each with name, description, price and image | High | Pass |
| TC-07 | Product list | Sort by price, low to high | Choose `Price (low to high)` in the sort dropdown | Prices ascend: 7.99, 9.99, 15.99, 15.99, 29.99, 49.99 | Medium | Pass |
| TC-08 | Product list | Add one product to the cart | Click `Add to cart` on Sauce Labs Onesie | Button changes to `Remove`, header badge shows 1 | High | Pass |
| TC-09 | Product list | Add a second product | With one item in the cart, click `Add to cart` on another product | Badge increments by one | Medium | Pass |
| TC-10 | Cart | Cart contents | Add Sauce Labs Onesie, open the cart | One line: name, description, quantity 1, price 7.99 | High | Pass |
| TC-11 | Cart | Remove a line | Open the cart, click `Remove` | Line disappears, cart is empty, badge cleared | High | Pass |
| TC-12 | Cart | Continue shopping | Open the cart, click `Continue Shopping` | Returns to the product list | Low | Pass |
| TC-13 | Checkout | Empty customer information | Cart with one item, click `Checkout`, click `Continue` with all fields empty | `Error: First Name is required`, stays on the form | High | Pass |
| TC-14 | Checkout | First name of spaces only | First Name = three spaces, Last Name = Youssef, Zip = 44519, click `Continue` | Rejected: a blank first name is still blank | High | **Fail - BUG-004** |
| TC-15 | Checkout | Invalid postal code | First Name = Nasser, Last Name = Youssef, Zip = `abc-xyz`, click `Continue` | Rejected as an invalid postal code | Medium | **Fail - BUG-005** |
| TC-16 | Checkout | Order overview totals | Add Sauce Labs Onesie (7.99), complete the form, open the overview | Item total 7.99, tax 0.64, total 8.63 | High | Pass |
| TC-17 | Checkout | Complete the order | On the overview, click `Finish` | `Checkout: Complete!` and `Thank you for your order!` | High | Pass |
| TC-18 | Problem account | Product images are distinct | Log in as `problem_user`, compare the six product images | Each product shows its own photo | Medium | **Fail - BUG-001** |
| TC-19 | Problem account | Sorting applies | Log in as `problem_user`, choose `Price (low to high)` | The list reorders and the dropdown keeps the choice | Medium | **Fail - BUG-002** |
| TC-20 | Problem account | Last name accepts input | Log in as `problem_user`, add an item, open Checkout, type in Last Name | The field takes the text and First Name is unchanged | High | **Fail - BUG-003** |
