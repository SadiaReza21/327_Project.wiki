# Bazar Kori - Extended Use Cases

## $$\text{1. Buyer Signup and Login}$$
**Actor:** Buyer  
**Scenario:**  
1. Buyer navigates to the signup page and enters their name, phone number, email address, and password.  
2. The system validates the email format (must contain '@' and a valid domain) and enforces password rules (at least 8 characters including a special symbol).  
3. Upon successful validation, the system checks if the email is unique in the database.  
4. If unique, the system creates a new account, stores the details in the database, and displays the message: "Account created successfully!".  
5. For login, the buyer navigates to the login page and enters their email and password.  
6. The system verifies the credentials against the database.  
7. Upon successful verification, the system grants access to the buyer's dashboard or home page.  

**Exception:**  
- Any required field blank: “All fields are required.”  
- Invalid email/password: “Enter a valid email address or password.”  
- Email exists: “Email already registered. Please log in.”  
- Empty email/password during login: “Email and password are required.”  
- Invalid credentials during login: “Incorrect email or password.”  
- Database connection failure.

**Preconditions:**  
- Network connectivity and compatible device/browser.  
- Database is available.  
- Signup: No existing account with the buyer's email.  
- Login: Existing buyer account must be present.  

**Postconditions:**  
- **Success:** Account created or login successful, redirected to dashboard.  
- **Failure:** Validation errors shown; no session created.  

---

## $$\text{2. System Administrator Login}$$
**Actor:** System Administrator  
**Scenario:**  
1. Admin enters email/username and password.  
2. System verifies credentials in the database.  
3. On success, redirects to the admin dashboard and displays “Login successful. Welcome back!”  

**Exception:**  
- Empty fields: “Username and password are required.”  
- Invalid credentials: “Invalid username or password.”  
- Non-existent user: “Unauthorized access. Contact the system administrator.” 
- Database connection failure. 

**Preconditions:**  
- Admin login page accessible.  
- Valid credentials pre-registered.  
- Internet connection and compatible device required.  

**Postconditions:**  
- **Success:** Admin authenticated, full dashboard access granted, login logged.  
- **Failure:** No session; login page remains, attempt logged.  

---

## $$\text{3. Profile Management of Buyer}$$
**Actor:** Authenticated Buyer  
**Scenario:**  
1. Buyer navigates to profile page and views current details.  
2. **Update:** Edits name, phone, address, etc., submits changes.  
3. System validates input formats.  
4. Saves changes to the database.  
5. Displays: “Profile updated successfully!”.  
6. **Delete:** Buyer confirms account deletion.  
7. System removes the account, logs out buyer, redirects to home/login page.  

**Exception:**  
- Invalid format: “Invalid Format!”  
- Required field empty: “This field is required.”  
- Database connection failure.

**Preconditions:**  
- Buyer logged in with a valid session.  
- Profile management page accessible.  
- Account exists in the database.  

**Postconditions:**  
- **Update Success:** Profile updated.  
- **Delete Success:** Account deleted, buyer logged out.  
- **Failure:** No changes saved.  

---

## $$\text{4. Product Listing}$$
**Actor:** Administrator  
**Scenario:**  
1. Admin clicks “Add Product” on dashboard.  
2. Admin fills product information fields and attaches photo.  
3. Admin submits product to system.  

**Exception:**  
- Page not available.  
- Database connection failure.  

**Preconditions:**  
- Admin logged in with valid credentials.  
- Navigated to correct page.  

**Postconditions:**  
- Missing fields: “Please fill all required fields.”  
- Invalid data: Error message.  
- Success: Confirmation message, redirected to dashboard.  

---

## $$\text{5. Update and Delete Product}$$
**Actor:** Administrator  
**Scenario:**  
1. Admin clicks edit icon on product card.  
2. Updates or cancels changes, saves if valid.  
3. Admin can delete/ archive the product.  

**Exception:**  
- Page not found.  
- Database connection failure.  

**Preconditions:**  
- Admin logged in with valid credentials.  
- Correct product selected.  

**Postconditions:**  
- Validation errors shown if any.  
- Success: Confirmation message, product updated/deleted, archived products visible to admin only.  

---

## $$\text{6. Display Products on Home Page}$$
**Actor:** Buyer  
**Scenario:**  
1. Buyer opens home page.  
2. System fetches and displays products (name, price, image, category).  
3. Products organized by sections, trending, low-stock highlighted.  
4. Buyer clicks product for details.  

**Exception:**  
- Missing product information: Product not displayed.  
- Empty category: “No products available.”  
- Data fetch error: “Unable to load products. Please try again later.”  

**Preconditions:**  
- Network connectivity.  
- Products exist in database.  
- Home page and server operational.  

**Postconditions:**  
- **Success:** Products displayed dynamically with correct info.  
- **Failure:** Missing products excluded, relevant error messages displayed.  

---

## $$\text{7. Search Products by Name and Category}$$
**Actor:** Buyer  
**Scenario:**  
1. Buyer navigates to Search bar.  
2. Buyer enters product name/category.  
3. System validates input and queries database.  
4. Matching products displayed with details.  
5. Buyer refines search with filters.  

**Exception:**  
- No matching products: “No products found.”  
- Empty input: “Please enter a product name or select a category.”  
- Database unavailable: “Unable to load search results.”  

**Preconditions:**  
- Buyer has network and compatible device.  
- Product data available in database.  

**Postconditions:**  
- Matching products displayed.  
- No results: relevant message shown.  

---

## $$\text{8. Filter Product}$$
**Actor:** Buyer  
**Scenario:**  
1. Buyer clicks hamburger icon.  
2. Sidebar appears, selects category and price range.  

**Exception:**  
- Page not found.  
- Database connection failure.  

**Preconditions:**  
- Price range integers required.  

**Postconditions:**  
- Products in range displayed.  
- No match: “We are sorry. No matching product found.”  

---

## $$\text{9.Add Product to Shopping Cart and Checkout}$$
**Actor:** Buyer


**Scenario:**

1. The buyer selects a product from either the product listing page or the product details page.
2. The system displays product information including availability, price, and quantity options.
3. The buyer clicks **“Add to Cart”**, and the system instantly adds the selected product to the cart.
4. The buyer may modify the cart by updating product quantities, removing items, or applying filters to refine selections.
5. The buyer proceeds to the **Checkout** page where the system displays:

   * complete order summary
   * product list
   * shipping charges
   * discount details
   * final payable amount
   * available payment options
6. The buyer selects a payment option and confirms the order.
7. The system processes the transaction, confirms the order, sends an email/SMS confirmation, and stores the order information in the database for future viewing in order history.


**Exception:**

* **Server error:** Displays “Something went wrong. Please try again.”
* **Out-of-stock product:** Shows “Stock Out” or “Item currently unavailable.”
* **Empty cart at checkout:** Displays “Your cart is empty.”
* **Payment gateway failure / timeout:** Shows an appropriate payment error and cancels the process.
* **Network interruption:** Unsaved cart items may be lost.


**Preconditions:**

* Buyer must be logged in.
* Products must exist in the system with stock availability.
* Database and server must be operational.
* Stable internet connection.

**Postconditions:**

***Success:***

* Items successfully added to cart.
* Order is placed and stored in the database.
* Buyer receives SMS/email confirmation.

***Failure:***

* No order is created.
* System displays relevant error messages; cart remains unchanged.


---

## $$\text{10. Product Inventory Management}$$
**Actor:** Seller  
**Scenario:**  
1. Seller navigates to inventory section.  
2. Adds product with details.  
3. System validates input and saves product.  
4. Seller updates products; stock auto-updates after sale.  
5. Inventory dashboard shows stock, low-stock alerts, recent sales.  

**Exception:**  
- Missing information: “Please complete all required fields.”  
- Invalid image: Error prompt.  
- Active orders: “Cannot delete/update product with active orders.”  
- Technical error: Changes stored until sync succeeds.  

**Preconditions:**  
- Seller logged in.  
- Inventory section accessible.  
- Products exist in database.  

**Postconditions:**  
- **Success:** Inventory updated, stock accurate.  
- **Failure:** No changes applied; original inventory retained.  
