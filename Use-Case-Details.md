# Use Case Details

### 1. Use Case Title: Register to EasyBuy

**Actor:** User

**Scenario:**

1. Go to the EasyBuy E-commerce web-application URL.
2. The user has to input Input first name and last name.
3. The user input e-mail address.
4. The user has to input the phone number.
5. The user has to set a Password.

**Pre-condition:**

1. The web-application access URL has to be valid and working.
2. The system will have to be working proficiently.
3. Successful database connection.
4. Input valid information.

**Post-condition:**

1. The user will be successfully registered on the system and will become "Registered Member".
2. The user will be able to explore the home page.
3. The user will be able to purchase his/her desired product.

**Exception:**

1. Easybuy web-application registration URL error.
2. No database connection.
3. Internet connection fails.
4. System failure, need a reboot.

### 2. Use Case Title: Login to the system

**Actor:** Registered member

**Scenario:** 

1. Input User Name and Password
2. Save Name and password(cookies)
3. Input VISA card number
4. Asking for saving Visa Card number 
5. Remember password.

**Pre-condition:**

1. URL of the login page from a web browser.

**Post-condition:**

1. Successful login – Logging in to the system.
2. Unsuccessful login- Stay on the same page showing.
3. Exception – Stay on the same page if possible.

**Exception:**

1. Required page not found
2. No database connection

### 3. Use Case Title: View and select products from the product list

**Actor:** Registered member

**Scenario:**

1.	The registered members have to log in to the system.
2.	The registered members will be able to see all the products available for purchase on the homepage.
3.	The registered members can browse through the products by category. The products will be organized by their categories.
4.	There will be a pagination system so that the registered members can browse more products on multiple pages.
5.	On the homepage, Home, Checkout, Products, and the Cart option will be available for the registered members to navigate between pages.
6.	In a single product block, the price category and its label (new/bestseller) will be mentioned for registered members' better product choices.
7.	A discount on a product will be shown on the product blocks.
8.	The registered member will be able to see the number of products added to the cart on the home page navigation bar.

**Pre-condition:**

1.	The user will have to be a registered member of the system.
2.	The registered member will have to log in to the system to view and browse through the product.

**Post-condition:**

1.	The registered member will be able to select his/her desired product.
2.	By selecting his/her desired product, the registered member will be navigated to its product detail page.
3.	From there, the registered member will be able to add the product to the cart and proceed with further checkout and payment process.

**Exception:**

1.	Product out of stock.
2.	No database connection.
3.	Home page not found.
4.	No products are available on the home page. 
5.	System failure, need a reboot.

### 4. Use Case Title: Add product to the cart 

**Actor:** Registered member

**Scenario:**

1.	By selecting the desired product from the homepage/product list, the registered member will be able to navigate to that product’s detail page.
2.	On the detail page, the registered member will be able to see a detailed description of the product’s specification and usage.
3.	The registered member will be able to see pictures of the product.
4.	The label and category of the product will be visible to the registered member on the product detail page.
5.	The registered member will be able to see if there is any discount available on the product.
6.	The registered member will be able to add the product to the cart or remove it from the cart from the product detail page.

**Pre-condition:**

1.	The registered member will have to log in to the system.
2.	The registered member will have to select his/her desired product from the product list/Home page.

**Post-condition:**

1.	If the product is added to the cart, it will be shown in the ordered product list.
2.	On the ordered product list, further modification in the purchase is possible.
3.	The registered member will be aware of the important specification of the product.
4.	The registered member can verify the product through its pictures.

**Exception:**

1.	Product detail page not loading.
2.	Wrong specification.
3.	Add to cart/remove from cart not applicable.
4.	Pictures not loading.
5.	Labels are not accurate.
6.	No database connection.
7.	Page not found.
8.	No products are available on the home page. 
9.	System failure, need a reboot.

### 5. Use Case Title: Modify ordered product list/cart

**Actor:** Register member

**Scenario:**

1.	The registered member will add his/her desired product to the cart.
2.	The product chosen by the registered member will be added to the list of products in the ordered product list/cart page.
3.	All the products ordered by the registered member will be visible to the registered member in one place.
4.	The registered member can see the price of each product on this page listed in a table.
5.	The registered member can increase or decrease the number of products he/she wants to purchase.
6.	The registered member can add or delete a product from the cart.
7.	A pop-up notification will be displayed every time the registered member adds a product in the cart or removes it from the cart.
8.	The registered member will be able to see the order total. The order total will be calculated by summing the prices of all the products being purchased.
9.	The registered member will be able to see the discount/offer available on the product.
10.	The registered member can go to the Home page directly if he/she wants to continue further shopping through the “Continue Shopping” option.
11.	The registered member will continue to checkout and payment process through the “Proceed to Checkout” option.

**Pre-condition:**

1.	The registered member will have to add his/her desired product to the cart from its product detailed page.
2.	The registered member will have to decide how many products or what products he/she wants. He/she will have to modify the ordered product list accordingly.

**Post-condition:**

1.	The registered will be navigated to the checkout page after proceeding with the checkout option and finalizing his/her order.
2.	The registered member will be able to continue his/her shopping if he/she wants to add more products to the cart (Different to the products which are already in the cart) or want to explore more and be sure about the specification of the chosen products.
3.	The registered member will be sure about his or her purchase (especially with the price) and proceed with the checkout process with surety.

**Exception:**

1.	Product out of stock.
2.	Making the purchased product amount zero.
3.	Order list not loading.
4.	No database connection.
5.	Page not found.
6.	System failure, need a reboot.

### 6. Use Case Title: Apply Promo code

**Author:** customer

**Scenario:**

1. Coupon code fixed by the admin user.
2. Specific customer can get coupon code via email through admin user.
3. specific product has their coupon code availability, not every product has coupon code.
4. It is also time-binding. Like, coupon code available till 2 days or a week, after that coupon is disappeared.

**Pre-condition:**

1. Coupon code is character Field.
2. Max length is fixed.
3. Coupon code must be similar to the admin user sent.

**Post-condition:**

1.	After getting coupon code user can apply it into the payment process.
2.	When applying the code it subtracts the total amount of the price because of some discount perspective.
3.	 One user can use coupon code only one time.
4.	After applying the coupon code, the writing field of the code is disappeared.
5.	A wrong coupon code is not acceptable. 
6.	Coupon code applies only to specific items of the product list.

**Exception:**

1.	Coupon code is fully dependent on the admin user. If the Admin user wanted to give their customer discount then they sent an email code.
2.	It is time-binding that’s why a customer has a limited time to apply it.
3.	Without coupon code, the admin user can set a direct discount amount without giving discount code to their customer.

### 7. Use Case Title: Proceed with Check out and payment

**Actor:** Registered member

**Scenario:**

1. Input product amount.
2. Check product details
3. Input VISA card number
4. Asking for saving Visa Card number 
5. Remember Card number for future transactions.
6. Input location details with zip code.
7. Input discount code if have.
8. Input the final amount of payment.

**Pre-condition:**

 1. URL of the login page from a web browser.

**Post-condition:**

1. Successful login – Logging in to the system.
2. Unsuccessful login- Stay on the same page showing.
3. Exception – Stay on the same page if possible.

**Exception:**

1. Required page not found.
2. No database connection