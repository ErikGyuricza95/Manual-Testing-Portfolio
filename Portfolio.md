# Manual Software Testing Portfolio – Webshop Project

I am an aspiring *Junior Software Tester* with practical experience gained through software testing training and hands-on projects.

During my training, I gained experience in manual and functional testing, writing test cases, documenting defects, and testing web applications. I have also worked with API testing using Postman and basic SQL queries using MySQL.

Technical Skills
* Testing Types: Manual, Functional, Smoke, Regression, and Exploratory Testing
* Test Management: Test Case Design, Test Documentation, Bug Reporting & Defect Tracking
* Tools: Jira, Azure DevOps, Chrome DevTools
* API & Database: Postman, REST API Basics, SQL, MySQL
* Methodologies: Agile and Scrum Fundamentals

Currently preparing for the *ISTQB Certified Tester Foundation Level (CTFL)* certification.

I consider logical thinking, attention to detail, and teamwork among my key strengths. I am motivated to develop my testing skills further and contribute to delivering reliable, high-quality software as part of a QA team.

## 📋 Sample Test Cases (E-Commerce Web Application)

Below are 15 sample test cases covering core e-commerce functionalities, including registration, authentication, product search, shopping cart management, promo codes, and checkout.

| ID | Test Case Name | Objective | Preconditions | Test Data | Execution Steps | Expected Result | Actual Result | Status | Priority | Type | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **TC-001** | Registration – Valid data | Verify that a new user account can be created successfully. | A valid, unregistered email address is available. | Email: `Teszt1@teszthardware.com`, Password: `Teszt1234` | 1. Open the website. 2. Navigate to the registration page. 3. Enter email and password. 4. Click the Register button. | The system creates the user account and confirms successful registration. | Registration is successful. Redirected to the homepage. | **Passed** | High | Positive | - |
| **TC-002** | Registration – Empty password field | Verify that the system rejects registration when the password field is left empty. | A valid, unregistered email address is available. | Email: `Teszt1@teszthardware.com`, Password: *(empty)* | 1. Open the website. 2. Navigate to the registration page. 3. Enter the email address. 4. Leave the password field empty. 5. Click the Register button. | Registration fails, and the error message *"Password cannot be empty"* is displayed. | Registration failed. The error message *"Password cannot be empty"* is displayed. | **Passed** | High | Negative | - |
| **TC-003** | Login – Valid credentials | Verify that a registered user can log in with valid credentials. | The user account is already registered. | Email: `Teszt1@teszthardware.com`, Password: `Teszt1234` | 1. Open the website. 2. Navigate to the login page. 3. Enter registered email and password. 4. Click the Login button. | The user is logged in and redirected to the homepage or user profile. | Login is successful. Redirected to the homepage. | **Passed** | High | Positive | - |
| **TC-004** | Login – Invalid password | Verify that the system rejects login when an incorrect password is entered. | The user account is registered. | Email: `Teszt1@teszthardware.com`, Password: `Teszt12345` | 1. Open the website. 2. Navigate to the login page. 3. Enter registered email and invalid password. 4. Click the Login button. | Login fails, and the error message *"Invalid username or password."* is displayed. | Login failed. System displays an invalid credentials error message. | **Passed** | High | Negative | - |
| **TC-005** | Login – Unregistered account | Verify that login is not possible with a non-existent user account. | No account is associated with the given email address. | Email: `Teszt1@teszthardware.com`, Password: `Teszt12345` | 1. Open the website. 2. Navigate to the login page. 3. Enter unregistered email and a password. 4. Click the Login button. | Login fails, access is denied, and an error message is displayed. | Redirected to the homepage despite the account not existing. | **Failed** | Critical | Negative | Logged as Bug Ticket #1 |
| **TC-006** | Product Search – Existing product (Enter key) | Verify that the search bar finds an available product using the Enter key. | The searched product is available in the store catalog. | Product: `NVIDIA RTX 5080` | 1. Open the website. 2. Click the search bar. 3. Type the product name. 4. Press Enter. | The searched product appears in the search results. | Search executes successfully, and the product appears in the results. | **Passed** | Medium | Positive | - |
| **TC-007** | Product Search – Non-existent product | Verify how the system handles a search for a product not in the catalog. | The searched product is not in the store catalog. | Product: `NVIDIA RTX 5028` | 1. Open the website. 2. Click the search bar. 3. Type the non-existent product name. 4. Initiate the search. | Search executes, no products are found, and a clear *"No results"* message is displayed. | Search executes, and no matching products are returned. | **Passed** | Medium | Negative | - |
| **TC-008** | Product Search – Using search button | Verify that search initiates properly when clicking the search icon/button. | The searched product is available in the store catalog. | Product: `NVIDIA RTX 5080` | 1. Open the website. 2. Click the search bar. 3. Type the product name. 4. Click the Search button. | The search initiates and displays the matching product. | Clicking the Search button triggers no action; search is not executed. | **Failed** | High | Positive | Logged as Bug Ticket #2 |
| **TC-009** | Add to Cart – From product details page | Verify that a product can be added to the cart from its details page. | User is logged in. Product exists and is in stock. | Product: `NVIDIA RTX 5080` | 1. Open the website. 2. Search for `NVIDIA RTX 5080`. 3. Open the product details page. 4. Click the Add to Cart button. | Product details page opens, and the item is added to the cart. | Product details page opens, and the item is successfully added to the cart. | **Passed** | High | Positive | - |
| **TC-010** | Add to Cart – Quick add from product list | Verify that a product can be added directly from the search results list. | User is logged in. Product exists and is in stock. | Product: `NVIDIA RTX 5080` | 1. Open the website. 2. Search for `NVIDIA RTX 5080`. 3. Click the Add to Cart button on the product card. | The item is added to the cart, and a confirmation message is displayed. | Clicking the Add to Cart button does not add the item to the cart. | **Failed** | Critical | Positive | Logged as Bug Ticket #3 |
| **TC-011** | Remove Product from Cart | Verify that an added product can be removed from the shopping cart. | User is logged in. Cart contains at least one item. | Cart item: `NVIDIA RTX 5080` | 1. Open the cart. 2. Locate `NVIDIA RTX 5080`. 3. Click the delete/trash icon next to the item. | The item is removed, and the cart contents and total price update accordingly. | The item is successfully removed from the cart. | **Passed** | High | Positive | - |
| **TC-012** | Promo Code – Valid coupon | Verify that the system accepts a valid coupon code and applies the discount. | User is logged in. Cart contains an eligible item. Coupon is active. | Product: `NVIDIA RTX 5080`, Coupon: `GRP20` | 1. Open the cart. 2. Enter `GRP20` into the promo code field. 3. Click Apply. 4. Verify discount and total price. | The system accepts the code and applies a 20% discount to the total. | After entering the code, the product price is reduced by 20%. | **Passed** | Medium | Positive | - |
| **TC-013** | Promo Code – Invalid coupon | Verify that the system rejects an invalid coupon code. | User is logged in. Cart contains at least one item. | Product: `NVIDIA RTX 5080`, Coupon: `GRP20-T` | 1. Open the cart. 2. Enter `GRP20-T` into the promo code field. 3. Click Apply. | No discount is applied, and the error message *"Invalid code."* is displayed. | No discount is applied, and the error message *"Invalid code."* is displayed. | **Passed** | Medium | Negative | - |
| **TC-014** | Checkout – Successful order | Verify that a user can complete the entire checkout process. | User is logged in. Cart is not empty. Valid billing/shipping data available. | Email: `Teszt1@teszthardware.com`, Name: `Teszt János`, Valid address details | 1. Open the cart and click Proceed. 2. Enter billing and shipping details. 3. Select payment method. 4. Review order. 5. Click Place Order. | Order is placed successfully, and a confirmation email/screen is generated. | Order is created successfully, and the confirmation email is sent. | **Passed** | High | Positive | - |
| **TC-015** | Checkout – Missing mandatory fields | Verify that the system prevents order placement if required billing fields are empty. | User is logged in. Cart is not empty. | At least one required billing field left blank. | 1. Open the cart and click Proceed. 2. Leave at least one mandatory billing field empty. 3. Fill in remaining required fields. 4. Click Place Order. | Order is not created. System prompts to fill in the required fields. | Order is not created. System displays *"Field cannot be empty."* error. | **Passed** | High | Negative | - |

Sample Bug Reports

Below are the detailed defect reports logged during the execution of the failed test cases (`TC-005`, `TC-008`, and `TC-010`).

Bug Ticket #1: Unregistered user is redirected to the homepage upon login attempt
* Related Test Case: `TC-005`
* Severity: Critical
* Priority: High
* Environment: Windows 11, Google Chrome (v131.0), Desktop
* Preconditions: No account is registered with the email address `Teszt1@teszthardware.com`.

Steps to Reproduce:
1. Open the webshop homepage.
2. Navigate to the *Login* page.
3. Enter the unregistered email address: `Teszt1@teszthardware.com`.
4. Enter a password: `Teszt12345`.
5. Click the *Login* button.

Expected Result:
Access should be denied, the user remains on the login page, and an error message (e.g., "Invalid username or password") is displayed.

Actual Result:
The system accepts the submission without validation and redirects the user to the homepage as if logged in.

---

Bug Ticket #2: Clicking the Search button does not trigger product search
* Related Test Case: `TC-008`
* Severity: Major
* Priority: High
* Environment: Windows 11, Google Chrome (v131.0), Desktop
* Preconditions: The product `NVIDIA RTX 5080` exists in the store catalog.

Steps to Reproduce:
1. Open the webshop homepage.
2. Click on the header search bar.
3. Type `NVIDIA RTX 5080` into the search field.
4. Click the *Search* (magnifying glass) button next to the input field.

Expected Result:
The search query executes, and the user is navigated to the search results page displaying the `NVIDIA RTX 5080` product.

Actual Result:
Clicking the Search button triggers no action; the page remains static and no search request is sent (Note: Pressing the `Enter` key works as expected, see `TC-006`).

---

Bug Ticket #3: "Add to Cart" button on product cards fails to add items to the cart
* Related Test Case: `TC-010`
* Severity: Critical
* Priority: Critical
* Environment: Windows 11, Google Chrome (v131.0), Desktop
* Preconditions: User is logged in. The product `NVIDIA RTX 5080` is in stock.

Steps to Reproduce:
1. Open the webshop homepage.
2. Search for `NVIDIA RTX 5080` (using the `Enter` key).
3. On the search results page, locate the product card for `NVIDIA RTX 5080`.
4. Click the *Add to Cart* button directly on the product card.

Expected Result:
The item is added to the shopping cart, the cart badge counter increments by 1, and a confirmation notification is displayed.

Actual Result:
Nothing happens when clicking the button; the cart remains empty (Note: Adding the item from the Product Details Page works properly, see `TC-009`).
