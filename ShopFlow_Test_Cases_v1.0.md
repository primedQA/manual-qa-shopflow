# ShopFlow Test Cases
**Version:** 1.0 | **Environment:** STAGING | **Total:** 56 test cases across 9 sections

---

## Table of Contents
1. [Authentication](#1-authentication)
2. [Product Catalog](#2-product-catalog)
3. [Shopping Cart](#3-shopping-cart)
4. [Checkout Flow](#4-checkout-flow)
5. [Guest Checkout](#5-guest-checkout-new--v24)
6. [Payment — Stripe](#6-payment--stripe-regression)
7. [Payment — PayPal](#7-payment--paypal-new--v24)
8. [Order Management](#8-order-management)
9. [Negative and Security Testing](#9-negative-and-security-testing)

---

## Coverage Summary

| # | Feature Area | Test Cases | Notes |
|---|---|---|---|
| 1 | Authentication | 10 | Registration, login, lockout, password reset, session |
| 2 | Product Catalog | 6 | Search, filter, sort, PDP, out-of-stock |
| 3 | Shopping Cart | 9 | Add/remove/update, persistence, promo codes |
| 4 | Checkout Flow | 6 | Address validation, shipping, tax, order summary |
| 5 | Guest Checkout | 6 | New in v2.4 — full guest flow, isolation from accounts |
| 6 | Payment — Stripe | 6 | Regression suite: success, decline, 3DS, expired card |
| 7 | Payment — PayPal | 6 | New in v2.4 — full PayPal sandbox flow |
| 8 | Order Management | 5 | Order history, cancellation, email confirmation |
| 9 | Negative / Security | 6 | SQL injection, XSS, price manipulation, auth bypass |
| | **Total** | **56** | |

---

## 1. Authentication

| TC ID | Test Case Title | Preconditions | Steps | Expected Result | Priority |
|---|---|---|---|---|---|
| TC-AUTH-001 | Successful user registration with valid data | No existing account with email | 1. Enter first name, last name, valid email, strong password 2. Confirm password 3. Accept T&C 4. Click Register | Account created. Redirect to /dashboard. Welcome email sent. | 🔴 Critical |
| TC-AUTH-002 | Registration fails with duplicate email | Account exists for test@shopflow.com | 1. Navigate to /register 2. Enter test@shopflow.com 3. Complete all fields 4. Click Register | Error: 'An account with this email address already exists.' No duplicate record created. | 🔴 Critical |
| TC-AUTH-003 | Registration fails when passwords do not match | User on /register page | 1. Enter Password: Password123! 2. Enter Confirm Password: Password456! 3. Click Register | Inline validation error on Confirm Password field. Form not submitted. | 🟠 High |
| TC-AUTH-004 | Successful login with valid credentials | Registered verified user account exists | 1. Navigate to /login 2. Enter valid email and password 3. Click Sign In | User authenticated. Redirect to /dashboard. Username displayed in nav bar. | 🔴 Critical |
| TC-AUTH-005 | Login fails with incorrect password | Registered user account exists | 1. Navigate to /login 2. Enter correct email, wrong password 3. Click Sign In | Error: 'Invalid email or password.' No indication of which field is wrong. Account not locked on first attempt. | 🔴 Critical |
| TC-AUTH-006 | Account locks after 5 consecutive failed login attempts | Registered user account exists | 1. Attempt login with wrong password 5 times 2. Attempt 6th login | On 5th failure: account locked message. On 6th attempt: 'Account locked. Check your email.' Lockout email sent. | 🟠 High |
| TC-AUTH-007 | Password reset email sent for valid email address | Registered user account exists | 1. Navigate to /forgot-password 2. Enter registered email 3. Click Send Reset Link | Success message displayed. Reset email sent within 60 seconds. Link is single-use and expires in 24 hours. | 🟠 High |
| TC-AUTH-008 | Password reset link expires after 24 hours | Valid reset link generated > 24 hours ago | 1. Click expired reset link 2. Attempt to set new password | Page displays: 'This link has expired. Please request a new password reset.' Original password unchanged. | 🟡 Medium |
| TC-AUTH-009 | User can successfully log out | User is logged in and on /dashboard | 1. Click account menu in nav bar 2. Click 'Sign Out' | Session terminated. Redirect to homepage. Back button does not restore authenticated session. | 🟠 High |
| TC-AUTH-010 | Authenticated session persists across page refresh | User is logged in | 1. Navigate to /products 2. Refresh browser 3. Navigate to /account | User remains authenticated. Session cookie valid for configured session duration. | 🟡 Medium |

---

## 2. Product Catalog

| TC ID | Test Case Title | Preconditions | Steps | Expected Result | Priority |
|---|---|---|---|---|---|
| TC-CAT-001 | Product search returns relevant results | Catalog contains 'running shoes' | 1. Navigate to /products 2. Enter 'running shoes' in search bar 3. Press Enter | Results page displays matching products. Result count shown. No irrelevant categories displayed. | 🟠 High |
| TC-CAT-002 | Search with no matching results shows empty state | Product catalog seeded | 1. Search for 'xkzqwerty123' 2. Review results page | Empty state: 'No products found for xkzqwerty123.' Search suggestions shown. No server error. | 🟡 Medium |
| TC-CAT-003 | Product filter by category narrows results correctly | Multiple product categories exist | 1. Navigate to /products 2. Select 'Footwear' from category filter 3. Review results | Only footwear products displayed. Product count updates. Filter selection is visually indicated. | 🟠 High |
| TC-CAT-004 | Product sort by price low to high works correctly | Products with varying prices in catalog | 1. Navigate to /products 2. Select sort: 'Price: Low to High' | Products displayed in ascending price order. First item has lowest price. Last item has highest. | 🟡 Medium |
| TC-CAT-005 | Product detail page displays all required information | Product exists with images, description, pricing | 1. Click on any product from /products 2. Review product detail page | Page shows: product name, price, description, image, stock status, variant selector, Add to Cart button, and breadcrumb. | 🟠 High |
| TC-CAT-006 | Out of stock product cannot be added to cart | At least one out-of-stock product exists | 1. Navigate to an out-of-stock product detail page 2. Attempt to click Add to Cart | Add to Cart button is disabled or replaced with 'Out of Stock'. No cart item added. No error thrown. | 🟠 High |

---

## 3. Shopping Cart

| TC ID | Test Case Title | Preconditions | Steps | Expected Result | Priority |
|---|---|---|---|---|---|
| TC-CART-001 | Add single item to cart from product detail page | User on a product detail page. Product is in stock. | 1. Select a size/variant if required 2. Click 'Add to Cart' 3. View cart icon | Cart count increments by 1. Item appears in cart with correct name, variant, price, and quantity of 1. | 🔴 Critical |
| TC-CART-002 | Update item quantity in cart | Cart contains at least one item | 1. Navigate to /cart 2. Change quantity from 1 to 3 3. Confirm/update | Quantity updates to 3. Line item total recalculates (unit price × 3). Cart subtotal updates correctly. | 🔴 Critical |
| TC-CART-003 | Remove item from cart | Cart contains at least one item | 1. Navigate to /cart 2. Click Remove/Delete on an item | Item removed from cart. Subtotal updates. If cart is empty, empty cart state is displayed. | 🔴 Critical |
| TC-CART-004 | Cart subtotal calculates correctly with multiple items | Cart is empty | 1. Add Product A ($25.99) 2. Add Product B ($14.50) 3. View cart | Subtotal shows $40.49. Each line item shows correct unit price. Tax and shipping not included in subtotal. | 🔴 Critical |
| TC-CART-005 | Cart persists after page refresh for logged-in user | User is logged in. Cart contains items. | 1. Add items to cart 2. Refresh the page 3. Navigate to /cart | Cart contents unchanged after refresh. Persisted server-side. | 🟠 High |
| TC-CART-006 | Cart persists in localStorage for guest user after refresh | User is not logged in. Cart contains items. | 1. Add items to cart as guest 2. Refresh browser 3. Navigate to /cart | Cart contents retained via localStorage. Items unchanged. | 🟠 High |
| TC-CART-007 | Cannot add quantity exceeding stock limit | Product has stock limit of 5 units | 1. Add item to cart 2. Update quantity to 10 3. Attempt to proceed | Validation error: 'Only 5 units available.' Quantity capped at available stock. | 🟠 High |
| TC-CART-008 | Valid promo code applies correct discount | Promo code SAVE10 exists for 10% off | 1. Add items totalling $100 to cart 2. Enter SAVE10 in promo field 3. Apply | Discount of $10.00 applied. New subtotal shows $90.00. Promo code name confirmed. | 🟠 High |
| TC-CART-009 | Invalid promo code shows error message | Cart contains items | 1. Enter 'FAKECODE99' in promo field 2. Click Apply | Error: 'This promo code is invalid or expired.' No discount applied. Subtotal unchanged. | 🟡 Medium |

---

## 4. Checkout Flow

| TC ID | Test Case Title | Preconditions | Steps | Expected Result | Priority |
|---|---|---|---|---|---|
| TC-CHK-001 | Registered user completes checkout with saved address | User logged in, has saved address, cart has items | 1. Navigate to /cart 2. Click Checkout 3. Select saved address 4. Select Standard Shipping 5. Review order summary 6. Place order | Order placed. Confirmation page shown with order number. Confirmation email sent. Order appears in /account/orders with status 'Processing'. | 🔴 Critical |
| TC-CHK-002 | Checkout requires all mandatory address fields | User is on checkout address step | 1. Leave 'Address Line 1' blank 2. Attempt to proceed to next step | Inline validation error on Address Line 1. Cannot proceed without all required fields. | 🟠 High |
| TC-CHK-003 | Shipping cost updates when shipping method changes | User on checkout shipping step | 1. Select 'Standard Shipping' ($4.99) 2. Note order total 3. Switch to 'Express Shipping' ($12.99) | Order total increases by $8.00 when switching to Express. Shipping cost clearly itemized in order summary. | 🟠 High |
| TC-CHK-004 | Order summary shows correct breakdown before payment | User on checkout review/payment step | 1. Complete address and shipping steps 2. Review order summary on payment page | Summary shows: subtotal, shipping cost, taxes (if applicable), promo discount (if applied), and grand total. Figures match cart. | 🔴 Critical |
| TC-CHK-005 | Cannot proceed to payment with empty cart | Cart is empty | 1. Directly navigate to /checkout | Redirect to /cart with message: 'Your cart is empty. Add items before checking out.' | 🟠 High |
| TC-CHK-006 | Checkout shows correct tax calculation | Address in a tax-applicable region; cart has items | 1. Enter shipping address (e.g. California ZIP 90210) 2. Proceed to order review | Tax calculated at correct rate. Tax amount itemized separately. Grand total = subtotal + shipping + tax. | 🟠 High |

---

## 5. Guest Checkout *(New — v2.4)*

| TC ID | Test Case Title | Preconditions | Steps | Expected Result | Priority |
|---|---|---|---|---|---|
| TC-GUEST-001 | Guest user can complete full checkout without account | Cart has items, user is not logged in | 1. Navigate to /cart 2. Click 'Continue as Guest' 3. Enter email 4. Complete address, shipping, payment 5. Place order | Order placed. Confirmation page with order number. Confirmation email sent. No account created. | 🔴 Critical |
| TC-GUEST-002 | Guest checkout requires valid email address | Guest checkout step 1 | 1. Enter 'notanemail' in email field 2. Click Continue | Validation error: 'Please enter a valid email address.' Cannot proceed. | 🟠 High |
| TC-GUEST-003 | Guest order does not appear in registered account history | Guest order placed using same email as registered account | 1. Place order as guest using test@shopflow.com 2. Log in as test@shopflow.com 3. Navigate to /account/orders | Guest order does NOT appear in account order history. Guest and authenticated sessions are isolated. | 🔴 Critical |
| TC-GUEST-004 | Guest can track order using order number and email | Guest order placed and confirmed | 1. Navigate to /track-order 2. Enter order number and guest email 3. Submit | Order status page displays with current status, items ordered, and shipping details. | 🟠 High |
| TC-GUEST-005 | Registered user prompted to log in or continue as guest | User has account but is not logged in | 1. Add items to cart 2. Navigate to /checkout | Checkout offers two options: 'Sign In to Your Account' and 'Continue as Guest'. Both paths are functional. | 🟠 High |
| TC-GUEST-006 | Guest checkout confirmation email contains order details | Guest order completed | 1. Complete guest checkout 2. Check inbox of provided email | Email received within 5 minutes. Contains: order number, itemized summary, shipping address, estimated delivery, and tracking link. | 🟠 High |

---

## 6. Payment — Stripe *(Regression)*

| TC ID | Test Case Title | Preconditions | Steps | Expected Result | Priority |
|---|---|---|---|---|---|
| TC-PAY-001 | Successful payment with Stripe Visa test card | User on checkout payment step; cart has items | 1. Enter Stripe test card: `4242 4242 4242 4242` 2. Any future expiry, any CVC 3. Click Place Order | Payment authorized. Order confirmation displayed. Order status: 'Processing'. Stripe dashboard shows successful charge. | 🔴 Critical |
| TC-PAY-002 | Declined card shows appropriate error message | User on checkout payment step | 1. Enter Stripe decline card: `4000 0000 0000 0002` 2. Click Place Order | Payment declined. Error: 'Your card was declined. Please try a different payment method.' Order NOT created. | 🔴 Critical |
| TC-PAY-003 | Expired card is rejected at checkout | User on checkout payment step | 1. Enter valid card number 2. Enter past expiry date (e.g. 01/20) 3. Click Place Order | Error: 'Your card has expired.' Payment not attempted. Order not created. | 🟠 High |
| TC-PAY-004 | Insufficient funds card shows correct error | User on checkout payment step | 1. Enter Stripe insufficient funds card: `4000 0000 0000 9995` 2. Click Place Order | Error: 'Insufficient funds. Please use a different payment method.' Order not created. | 🟠 High |
| TC-PAY-005 | 3D Secure authentication completes successfully | User on checkout payment step | 1. Enter Stripe 3DS card: `4000 0025 0000 3155` 2. Click Place Order 3. Complete 3DS challenge | 3DS modal appears. After authentication: order placed, confirmation page shown. | 🟠 High |
| TC-PAY-006 | 3D Secure authentication failure prevents order creation | User on checkout payment step | 1. Enter Stripe 3DS card: `4000 0025 0000 3155` 2. Click Place Order 3. Cancel/fail 3DS challenge | Payment fails after 3DS cancellation. Error displayed. Order NOT created. Cart contents retained. | 🟠 High |

> **Reference:** [Stripe test card numbers](https://docs.stripe.com/testing)

---

## 7. Payment — PayPal *(New — v2.4)*

| TC ID | Test Case Title | Preconditions | Steps | Expected Result | Priority |
|---|---|---|---|---|---|
| TC-PAYPAL-001 | User can select PayPal as payment method | User on checkout payment step | 1. Review available payment options | PayPal is listed as a payment option alongside credit/debit card. PayPal logo clearly displayed. | 🔴 Critical |
| TC-PAYPAL-002 | Selecting PayPal redirects to PayPal sandbox login | User on checkout payment step | 1. Select PayPal 2. Click Continue with PayPal | User redirected to PayPal sandbox login page. ShopFlow order total displayed in PayPal checkout. | 🔴 Critical |
| TC-PAYPAL-003 | Successful PayPal payment completes order | PayPal sandbox buyer account available | 1. Select PayPal on checkout 2. Log in to sandbox buyer account 3. Approve payment | Redirect back to ShopFlow confirmation page. Order created with correct total. PayPal transaction ID stored with order. | 🔴 Critical |
| TC-PAYPAL-004 | Cancelling PayPal flow returns user to checkout | User redirected to PayPal payment page | 1. On PayPal page, click Cancel and return to ShopFlow | User returned to checkout payment step. Cart contents retained. No order created. No charge to PayPal account. | 🔴 Critical |
| TC-PAYPAL-005 | Order total in PayPal matches ShopFlow order total | Items in cart with known total | 1. Proceed to PayPal checkout 2. Compare amount shown on PayPal page | Amount shown in PayPal matches the grand total from ShopFlow order summary exactly. No discrepancy. | 🔴 Critical |
| TC-PAYPAL-006 | PayPal payment reflected correctly in order history | PayPal order completed | 1. Complete order via PayPal 2. Navigate to /account/orders 3. Open order | Order detail shows payment method as 'PayPal'. PayPal transaction reference stored. Correct amount charged. | 🟠 High |

> **Reference:** [PayPal Developer Sandbox](https://developer.paypal.com/tools/sandbox/)

---

## 8. Order Management

| TC ID | Test Case Title | Preconditions | Steps | Expected Result | Priority |
|---|---|---|---|---|---|
| TC-ORD-001 | Order appears in account history after successful checkout | User logged in, completed an order | 1. Navigate to /account/orders | Recent order listed with correct order number, date, item count, and total. Status shows 'Processing'. | 🟠 High |
| TC-ORD-002 | Order detail page shows all order information | At least one order exists in account | 1. Navigate to /account/orders 2. Click on an order | Detail page shows: order number, date, status, itemized list, shipping address, payment method, and order total. | 🟠 High |
| TC-ORD-003 | User can cancel an order in Processing status | Order exists with status 'Processing' | 1. Navigate to order detail 2. Click Cancel Order 3. Confirm cancellation | Order status updated to 'Cancelled'. Cancellation email sent. If card payment, refund initiated. | 🟠 High |
| TC-ORD-004 | Cannot cancel an order that has already shipped | Order exists with status 'Shipped' | 1. Navigate to order detail for shipped order 2. Observe available actions | Cancel Order button is not available for Shipped orders. Appropriate message shown. | 🟡 Medium |
| TC-ORD-005 | Order confirmation email is received after checkout | Order just placed | 1. Check inbox of registered email after completing checkout | Email received within 5 minutes. Contains order number, items, delivery address, total, and estimated delivery date. | 🟠 High |

---

## 9. Negative and Security Testing

| TC ID | Test Case Title | Preconditions | Steps | Expected Result | Priority |
|---|---|---|---|---|---|
| TC-NEG-001 | SQL injection attempt in search field is safely handled | User on /products page | 1. Enter: `' OR '1'='1` in search field 2. Submit search | No SQL error exposed. No unexpected data returned. Application handles input safely. | 🔴 Critical |
| TC-NEG-002 | XSS attempt in product search is escaped | User on /products page | 1. Enter: `<script>alert('xss')</script>` in search field 2. Submit | Script is not executed. Input is escaped/sanitized. No alert dialog appears. | 🔴 Critical |
| TC-NEG-003 | Checkout total is not manipulated by client-side price editing | User on checkout page with items in cart | 1. Use browser dev tools to modify displayed price to $0.01 2. Attempt to place order | Server-side price validation rejects the manipulated total. No order placed at manipulated price. | 🔴 Critical |
| TC-NEG-004 | Checkout form rejects extremely long input strings | User on checkout address form | 1. Enter a 500-character string in 'Address Line 1' 2. Attempt to proceed | Input truncated at field limit OR validation error shown. Form does not crash. | 🟡 Medium |
| TC-NEG-005 | Direct URL access to checkout is blocked for unauthenticated guest without cart | User is not logged in and has empty cart | 1. Directly navigate to /checkout/payment | Redirect to /cart or /login. Cannot access deep checkout URL without a valid session and cart. | 🟠 High |
| TC-NEG-006 | Accessing another user's order via direct URL is blocked | User A is logged in. User B has order #12345. | 1. User A navigates directly to /account/orders/12345 | 403 Forbidden or redirect to User A's own orders. Order #12345 (owned by User B) is not accessible. No data leakage. | 🔴 Critical |

---

*ShopFlow E-Commerce Platform | QA Consultancy Portfolio | For demonstration purposes only*
