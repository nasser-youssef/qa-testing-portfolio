# Smoke checklist - Sauce Demo purchase journey

Run before a release, top to bottom, about ten minutes. Each line is one action and one check.

- [ ] Login page loads with the Username, Password and Login controls
- [ ] `standard_user` / `secret_sauce` logs in
- [ ] Product list shows 6 products with name, price and image
- [ ] Sort `Price (low to high)` puts the cheapest product first
- [ ] `Add to cart` changes to `Remove` and the header badge shows 1
- [ ] Cart opens with the right product, quantity and price
- [ ] `Remove` empties the cart and clears the badge
- [ ] `Continue Shopping` returns to the product list
- [ ] `Checkout` opens the customer information form
- [ ] `Continue` with empty fields shows `Error: First Name is required`
- [ ] A complete form opens the overview with item total, tax and total
- [ ] `Finish` shows `Checkout: Complete!` and `Thank you for your order!`
- [ ] `locked_out_user` is refused with the locked-out message
- [ ] Logging out ends the session; the product list is no longer reachable
