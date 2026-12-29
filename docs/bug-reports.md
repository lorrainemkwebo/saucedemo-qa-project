# Bug Reports: SauceDemo (standard_user)

## Bug Report 001: Postal code accepts letters and symbols

**Site:** https://www.saucedemo.com
**User:** standard_user
**Severity:** Low to Medium
**Status:** Open

### Steps to reproduce
1. Log in as `standard_user`.
2. Add any item to the cart and open the cart.
3. Click Checkout.
4. Enter a first name and last name.
5. In the postal code field, enter letters (`abcde`) or symbols (`!!@@`).
6. Click Continue.

### Expected result
An error message says the postal code is invalid.

### Actual result
The form accepts the input and moves to the checkout overview page.

### Related test cases
TC-10, TC-20

---

## Bug Report 002: Checkout is allowed with an empty cart

**Site:** https://www.saucedemo.com
**User:** standard_user
**Severity:** Medium
**Status:** Open

### Steps to reproduce
1. Log in as `standard_user`.
2. Make sure the cart is empty.
3. Click the cart icon.
4. Click Checkout.

### Expected result
The user is blocked or sees a message that the cart is empty.

### Actual result
The checkout information page opens with no message.

### Related test case
TC-15

---

## Bug Report 003: Cancel on the checkout overview logs the user out

**Site:** https://www.saucedemo.com
**User:** standard_user
**Severity:** Medium
**Status:** Open

### Steps to reproduce
1. Log in as `standard_user`.
2. Add an item to the cart, open the cart and click Checkout.
3. Enter a first name, last name and postal code, then click Continue.
4. On the checkout overview page, click Cancel.

### Expected result
The user returns to the products page and stays logged in.

### Actual result
The user is logged out and taken to the login page.

### Related test case
TC-17