# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: e2e/e2e-order-flow.spec.ts >> E2E User Journey - Automation Exercise >> Complete Flow: Register User -> Add Product to Cart -> Checkout -> Place Order -> Teardown
- Location: tests/e2e/e2e-order-flow.spec.ts:5:7

# Error details

```
Error: expect(page).toHaveURL(expected) failed

Expected pattern: /.*payment/
Received string:  "https://automationexercise.com/checkout"
Timeout: 15000ms

Call log:
  - Expect "toHaveURL" with timeout 15000ms
    33 × locator resolved to <html lang="en">…</html>
       - unexpected value "https://automationexercise.com/checkout"

```

```yaml
- banner:
  - link "Website for automation practice":
    - /url: /
    - img "Website for automation practice"
  - list:
    - listitem:
      - link " Home":
        - /url: /
    - listitem:
      - link " Products":
        - /url: /products
    - listitem:
      - link " Cart":
        - /url: /view_cart
    - listitem:
      - link " Logout":
        - /url: /logout
    - listitem:
      - link " Delete Account":
        - /url: /delete_account
    - listitem:
      - link " Test Cases":
        - /url: /test_cases
    - listitem:
      - link " API Testing":
        - /url: /api_list
    - listitem:
      - link " Video Tutorials":
        - /url: https://www.youtube.com/c/AutomationExercise
    - listitem:
      - link " Contact us":
        - /url: /contact_us
    - listitem:  Logged in as Lorine Walsh
- list:
  - listitem:
    - link "Home":
      - /url: /
  - listitem: Checkout
- heading "Address Details" [level=2]
- list:
  - listitem:
    - heading "Your delivery address" [level=3]
  - listitem: Mr. Lorine Walsh
  - listitem: Roob, Zieme and Bosco
  - listitem: 510 Melvin Orchard
  - listitem: Apt. 945
  - listitem: North Clairland Virginia 31045
  - listitem: United States
  - listitem: "5756068881"
- list:
  - listitem:
    - heading "Your billing address" [level=3]
  - listitem: Mr. Lorine Walsh
  - listitem: Roob, Zieme and Bosco
  - listitem: 510 Melvin Orchard
  - listitem: Apt. 945
  - listitem: North Clairland Virginia 31045
  - listitem: United States
  - listitem: "5756068881"
- heading "Review Your Order" [level=2]
- table:
  - rowgroup:
    - row "Item Description Price Quantity Total":
      - cell "Item"
      - cell "Description"
      - cell "Price"
      - cell "Quantity"
      - cell "Total"
      - cell
  - rowgroup:
    - row "Product Image Blue Top Women > Tops Rs. 500 1 Rs. 500":
      - cell "Product Image":
        - link "Product Image":
          - /url: ""
          - img "Product Image"
      - cell "Blue Top Women > Tops":
        - heading "Blue Top" [level=4]:
          - link "Blue Top":
            - /url: /product_details/1
        - paragraph: Women > Tops
      - cell "Rs. 500":
        - paragraph: Rs. 500
      - cell "1":
        - button "1"
      - cell "Rs. 500":
        - paragraph: Rs. 500
    - row "Total Amount Rs. 500":
      - cell
      - cell
      - cell "Total Amount":
        - heading "Total Amount" [level=4]
      - cell "Rs. 500":
        - paragraph: Rs. 500
- text: If you would like to add a comment about your order, please write it in the field below.
- textbox
- link "Place Order":
  - /url: /payment
- contentinfo:
  - heading "Subscription" [level=2]
  - textbox "Your email address"
  - button ""
  - paragraph: Get the most recent updates from our site and be updated your self...
  - paragraph:
    - text: Copyright © 2021 All rights reserved
    - link "Copyright Protection Service":
      - img
      - text: Copyright Protection Service
```

# Test source

```ts
  1  | import { test, expect } from '../../src/fixtures/test.fixture';
  2  | import { generateUserData, generatePaymentData } from '../../src/utils/testData';
  3  | 
  4  | test.describe('E2E User Journey - Automation Exercise', () => {
  5  |   test('Complete Flow: Register User -> Add Product to Cart -> Checkout -> Place Order -> Teardown', async ({
  6  |     homePage,
  7  |     authPage,
  8  |     productsPage,
  9  |     cartPage,
  10 |     checkoutPage,
  11 |     paymentPage,
  12 |     page,
  13 |   }) => {
  14 |     const user = generateUserData();
  15 |     const payment = generatePaymentData(user.name);
  16 | 
  17 |     // Step 1: Launch application and verify homepage
  18 |     await homePage.open();
  19 |     await expect(page).toHaveTitle(/Automation Exercise/);
  20 |     await homePage.captureScreenshot('01_homepage_loaded');
  21 | 
  22 |     // Step 2: Navigate to Signup / Login
  23 |     await homePage.clickSignupLogin();
  24 |     await expect(page).toHaveURL(/.*login/);
  25 | 
  26 |     // Step 3: Initiate Signup with dynamic user details
  27 |     await authPage.initiateSignup(user.name, user.email);
  28 | 
  29 |     // Step 4: Fill complete registration form and submit
  30 |     await authPage.fillAccountInformation(user);
  31 |     await expect(authPage.accountCreatedHeader).toBeVisible({ timeout: 15000 });
  32 |     await authPage.captureScreenshot('02_account_created');
  33 | 
  34 |     // Step 5: Continue to authenticated homepage
  35 |     await authPage.clickContinue();
  36 |     const isLoggedIn = await homePage.isLoggedInAs(user.name);
  37 |     expect(isLoggedIn).toBeTruthy();
  38 | 
  39 |     // Step 6: Navigate to Products catalog and add item to cart
  40 |     await homePage.clickProducts();
  41 |     await expect(page).toHaveURL(/.*products/);
  42 |     await productsPage.addFirstProductToCart();
  43 |     await productsPage.continueShopping();
  44 | 
  45 |     // Step 7: View Cart & Proceed to Checkout
  46 |     await homePage.clickCart();
  47 |     await expect(page).toHaveURL(/.*view_cart/);
  48 |     const cartCount = await cartPage.getCartItemCount();
  49 |     expect(cartCount).toBeGreaterThan(0);
  50 |     await cartPage.captureScreenshot('03_cart_items_verified');
  51 | 
  52 |     await cartPage.proceedToCheckout();
  53 |     await expect(page).toHaveURL(/.*checkout/);
  54 | 
  55 |     // Step 8: Add delivery comment & Place Order
  56 |     await checkoutPage.enterComment('High-priority SDET test order. Handle with care.');
  57 |     await checkoutPage.clickPlaceOrder();
> 58 |     await expect(page).toHaveURL(/.*payment/);
     |                        ^ Error: expect(page).toHaveURL(expected) failed
  59 | 
  60 |     // Step 9: Enter Payment details & Confirm Order
  61 |     await paymentPage.fillPaymentDetails(payment);
  62 |     await paymentPage.submitPayment();
  63 |     await expect(paymentPage.orderSuccessText).toBeVisible({ timeout: 15000 });
  64 |     await paymentPage.captureScreenshot('04_order_success_confirmed');
  65 | 
  66 |     // Step 10: Clean Teardown - Delete Account to leave system clean
  67 |     await paymentPage.clickContinue();
  68 |     await homePage.deleteAccount();
  69 |     await expect(authPage.accountDeletedHeader).toBeVisible({ timeout: 15000 });
  70 |     await authPage.captureScreenshot('05_account_deleted_teardown');
  71 |     await authPage.clickContinue();
  72 |   });
  73 | });
  74 | 
```