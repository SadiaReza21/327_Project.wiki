<div align="center">

# Software Requirements Specification

## for

# Bazar Kori – An Online Grocery Retail and Delivery Platform

---

### Authors:
Must. Yasmin Sultana Emu  
Sadia Reza  
Talha Muammar  
Fabliha Anbar Riadh  
Fariha Tasnim Pragga

---

**Date:** October 2025

</div>



# Chapter 1: Introduction

## 1.1 Purpose
**“Bazar Kori”** is a unified online grocery purchasing solution designed to simplify and enhance the way users shop for everyday goods and essentials.  
Built using **FastAPI**, the platform offers a modern, efficient, and scalable architecture that enhances performance and reliability for all users.

The system enables customers to browse, compare, and purchase grocery products from a wide range of categories — from freshly produced goods to all forms of convenience — all from their home with a few taps and scrolls on their phone. Users can easily add to their cart, manage orders, and track every delivery in real time.  
To accommodate various user needs, “Bazar Kori” caters to both casual buyers and premium subscribers, offering personalized recommendations, priority delivery, and exclusive discounts for premium users, ensuring a user-friendly, seamless, and secure experience.  

This **Software Requirements Specification (SRS)** defines the functional and non-functional requirements needed for “Bazar Kori” to achieve its goal of providing a comprehensive and efficient online grocery shopping experience.  

---

## 1.2 Target Audience
The **Software Requirements Specification (SRS)** is designed for a wide variety of stakeholders involved in the development, operation, and use of the system. These groups ensure that the platform meets its functional, technical, and business goals.  

### Key Stakeholders:
- **Administrators:** Oversee the system’s performance and ensure secure, smooth operation.  
- **Project Managers (PMs):** Monitor development, coordinate teams, and ensure project goals are achieved within scope and time.  
- **Developers:** Design, code, and implement core functionality using Python, FastAPI, etc.  
- **Testers and QA/QC Engineers:** Validate performance through testing, debugging, and quality assurance.  
- **Clients and Investors:** Assess project viability, scalability, and business potential.  
- **End Users (Customers):** Use the platform to browse, buy, and manage grocery items.  
- **Sellers/Administrators:** Manage product listings, stocks, and order fulfillment via the seller interface.  
- **Delivery Agents:** Handle assigned deliveries, update order statuses, and finalize deliveries.  
- **External Stakeholders (Payment/Logistics Partners):** Provide third-party integrations for seamless ecosystem interoperability.  

Conforming to each audience’s specific requirements, this SRS creates a **common ground among all stakeholders**, enabling efficient cooperation throughout the system’s development and deployment lifecycle.

---

## 1.3 Application Use Context
This section shows how various stakeholders interact with the grocery market system.  
All roles are important in the system’s lifecycle — from development and management to end-user operations — ensuring a smooth, safe, and efficient grocery shopping experience.

### 1.3.1 System Administrators
Operate and manage all aspects such as user accounts, product listings, roles, and database management.  
They also act as sellers where sales, inventory, and pricing are managed via the admin dashboard.  
There are two user types — **Admin** and **Customer** (no separate seller login).

### 1.3.2 Business Analysts (BAs)
Use analytics dashboards to explore sales data, customer behavior, and market trends.  
They gather feedback and propose system improvements to maintain competitiveness and user satisfaction.

### 1.3.3 Project Managers (PMs)
Ensure development aligns with user requirements and deadlines.  
They liaise with clients, developers, and stakeholders to coordinate deliverables and schedules.

### 1.3.4 Developers
Responsible for coding and maintaining the system using **Python FastAPI**.  
They integrate services like payments and delivery tracking, and manage deployments for reliability.

### 1.3.5 QA/QC Engineers
Perform **functional, performance, and security testing** to maintain quality.  
They record and address bugs, ensuring uniform reliability across all releases.

### 1.3.6 End Users (Buyers and Admins/Sellers)
- **Buyers:** Register, shop, manage carts, pay securely, save addresses, and leave reviews.  
  Premium buyers enjoy free shipping through a subscription.  
- **Admins/Sellers:** Manage listings, pricing, stock, checkout analytics, and purchase history.

### 1.3.7 Key Stakeholders (Leadership, Sales, Marketing)
Use system-generated reports and analytics for **strategic planning and growth tracking**.  
Although external marketing tools are not integrated, in-system analytics provide valuable business insight.

### 1.3.8 Test Engineers
Collaborate with QA/QC teams to perform **load, stress, and end-to-end testing**.  
Ensure that the platform can handle real-world user demands before deployment.

### 1.3.9 Investors / Sponsors
Provide funding and track project progress through financial, usage, and ROI reports.  
Although they lack live dashboards, they receive periodic comprehensive summaries and updates.  

---

## 1.4 Product Scope
“**Bazar Kori**” is a unified online grocery system that offers a seamless shopping experience for both customers and administrators.  
This section outlines the system’s goals, boundaries, and core functionalities.

### 1.4.1 Objective Overview
The platform simplifies and digitalizes grocery shopping.  
Customers can browse categorized products, manage carts, place orders, and make secure payments.  
Administrators manage inventory, process orders, support customers, and monitor sales via a centralized dashboard.  
Developed using **FastAPI**, it ensures scalability, responsiveness, and performance.

### 1.4.2 Expected Benefits and Key Goals
The key goal is to build a **dependable, scalable grocery platform** ensuring user satisfaction and operational efficiency.  

#### Key Benefits:
- Convenient, time-saving online shopping.  
- Categorized product browsing with search and filtering.  
- Secure payment and order tracking.  
- Reliable user authentication.  
- Efficient inventory management.  
- Reduced manual errors.  
- Enhanced customer feedback system.  
- Data-driven business insights.

### 1.4.3 Alignment with Corporate Vision
Supports digital transformation in retail and grocery markets.  
Empowers local vendors, promotes sustainability, and strengthens customer-centric business models.

### 1.4.4 Integration with Business Model
Connects business operations via **automated inventory, order tracking, and payment processing**.  
Customers can place orders remotely, while sellers manage listings directly within the platform.

---

## 1.5 Identified Risks
This section describes potential risks affecting project implementation, deployment, and performance.

### 1.5.1 Low User Engagement
Users may be less active due to unfamiliarity or competition from established grocery apps.

### 1.5.2 Administrative Overload
Admins may face high workloads managing users, data, and inventory manually.

### 1.5.3 Communication Gaps
Poor communication among stakeholders may lead to misunderstandings or project delays.

### 1.5.4 Lack of User Feedback
Limited early feedback could hinder refinement and reduce user satisfaction.

### 1.5.5 Scope Drift
Adding excessive new features may cause delays, misguidance, and confusion among teams.

### 1.5.6 Evolving Stakeholder Demands
Changing requirements may disrupt timelines or necessitate structural updates.

### 1.5.7 Data Security Threats
Potential risks include **unauthorized access, data leaks, or cyber threats** compromising sensitive information.

---
# Chapter 2: Description

## 2.1 User Classes and Characteristics

Our grocery shopping system consists of two major classes: **the Buyer class** and **the Admin class**.

### 2.1.1 User Class: Buyers
**Characteristics:**
- Buyers can create an account, log in, and manage personal information from their end.  
- Can view product details, including images, descriptions, prices, and reviews.  
- Can browse, search, and filter across various categories.  
- Add products to their carts and modify quantities before checkout.  
- Can place orders using secure payment gateways and receive order confirmation messages and invoices via email.  
- Will be able to view order history, provide product reviews, and reorder from that list.  

### 2.1.2 User Class: Administrator
**Characteristics:**
- Will be able to log in but not create an account.  
- Can add, update, and delete any product.  
- Edit product images, descriptions, and pricing.  
- Manage inventory after every successful delivery.  
- Receive and review customer orders.  
- Assign delivery agents and track delivery status.  
- Update order status (e.g., *Pending*, *Shipped*, *Delivered*, *Canceled*, etc.) so customers can see current progress.  
- Manage reviews and feedback from buyers.  
- Respond to buyers' queries and complaints.  
- Have full access to all classes for monitoring and maintenance.  

---

## 2.2 User Needs

### 2.2.1 Administrator
- **Product Listing and Management:**  
  Admins require an easy interface to list, update, and delete products. Features for uploading images and details are necessary.  
- **Order Management:**  
  Admins can cancel or modify orders and update inventory automatically.  
- **Communication:**  
  Messaging between sellers and buyers to clarify product details.  
- **Track Ratings:**  
  Ability to view and evaluate buyer ratings for quality assessment.  
- **Manage Buyers:**  
  Admins can monitor buyer accounts, sales data, and restrict fraudulent users.  
- **Responsiveness:**  
  The platform must be responsive across all device types.  

### 2.2.2 Buyers
- **Explore and Search:**  
  Intuitive interface for browsing categories, searching products by name, and applying filters.  
- **Order Placement:**  
  Add products to cart, adjust quantities, and select payment and delivery options. Orders can be updated or canceled within a specific time window.  
- **Communication:**  
  Buyers can message sellers for clarification or product inquiries.  
- **Provide Feedback:**  
  Buyers can rate and review products and delivery services.  
- **Responsiveness:**  
  Platform must be optimized for desktop, tablet, and mobile screens.  

### 2.2.3 General User Needs
- **User Authentication:**  
  Secure authentication to protect user accounts.  
- **Accessibility:**  
  The interface must be accessible across devices and operating systems.  
- **Notification:**  
  Timely alerts about order status, messages, and relevant updates.  

---

## 2.3 Operating Environment

### 2.3.1 Hardware Platform
- **Desktops:** Intel Core i5 or equivalent, 16GB RAM, 512GB SSD+  
- **Laptops:** Intel Core i5 or equivalent, 8GB RAM, 256GB SSD+  
- **Mobile Devices:**  
  - iOS (iPhone X and above)  
  - Android (Android 12.0 and above)  
- **Tablets:**  
  - iPad (iOS 14+)  
  - Android tablets (12.0+)  

### 2.3.2 Operating Systems and Versions
- **Windows:** 10 (64-bit), 11 (64-bit)  
- **macOS:** Monterey (12.0)+  
- **Linux:** Ubuntu 20.04 LTS+, Arch, Fedora 35+  
- **Mobile:** iOS 14+, Android 12.0+  

### 2.3.3 Software Components and Applications
- **Web Browsers:**  
  - Google Chrome (latest)  
  - Brave (latest)  
  - Mozilla Firefox (latest)  
  - Microsoft Edge (latest)  
  - Safari (latest)  
- **Mobile Applications:** iOS and Android native apps  
- **Payment Gateway SDKs**  
- **Inventory and Order Management Software**  
- **Push Notification Services**  

### 2.3.4 Database Compatibility
- MySQL 8.4+  
- PostgreSQL 15+  
- MongoDB 6.0+  
- Redis (for caching and session management)  

### 2.3.5 Integration and Interoperability
- RESTful APIs for internal/external communication  
- JSON for data interchange  
- Support for third-party systems  

### 2.3.6 Network Requirements
- Minimum **5 Mbps** internet connection  
- Support for Ethernet and Wi-Fi  
- SSL/TLS for secure transmission  

### 2.3.7 Security Considerations
- TLS/SSL encryption for all data transmission  
- Compatibility with standard firewalls  
- Secure authentication and authorization  
- Regular security patches and updates  

### 2.3.8 Cloud and Server Environment
- **Hosting:** AWS, Google Cloud, or Azure  
- **Minimum Server Specs:**  
  - 4-core CPU, 16GB RAM, 500GB SSD  
  - Load balancing for high traffic  
- **Features:**  
  - Containerization (Docker/Kubernetes)  
  - Auto-scaling  
  - Secure environment with firewalls  
  - Logging and performance monitoring  
  - Maintenance during off-peak hours  

---

## 2.4 Constraints

### 2.4.1 Technical Constraints
- Framework and tech selection for secure payments and authentication.  
- Scalability to handle user and product growth.  
- Limitations integrating with third-party logistics systems.  
- Compatibility with diverse devices and OS versions.  

### 2.4.2 Time Constraints
- Defined timelines for features like catalog, checkout, and delivery tracking.  
- Performance and security testing phases.  
- Launch planning based on market seasons.  

### 2.4.3 Budget Constraints
- Funds for hosting, databases, and infrastructure.  
- Fees for payment gateways and third-party APIs.  
- Mobile app development and maintenance costs.  
- Marketing and promotional expenses.  

### 2.4.4 Regulatory and Compliance Constraints
- Must comply with **local e-commerce and data protection laws**.  
- Must follow **consumer protection laws** (returns/refunds).  
- Age restrictions on certain regulated products.  

### 2.4.5 Resource Constraints
- Availability of skilled developers and cloud engineers.  
- Limited QA/testing workforce.  
- Need for customer support and logistics staff.  

### 2.4.6 Operational Constraints
- Requires stable internet connectivity for real-time updates.  
- Delivery limitations in remote regions.  
- Stock limitations based on supplier inventory.  

### 2.4.7 Security Constraints
- Maintain secure handling of user and payment data.  
- Role-based access control to prevent unauthorized actions.  
- Encryption standards must meet industry best practices.  

---

## 2.5 Assumptions

The system is designed under the following assumptions:

- Users will have a stable internet connection.  
- All users (buyers and admins) possess valid accounts.  
- Users have basic digital literacy.  
- Administrators are trained to manage system operations.  
- All input data (names, addresses, prices, etc.) are valid.  
- Payment gateways, including **Cash on Delivery**, function securely.  
- Buyers have verified phone numbers and mailing addresses.  
- No simultaneous conflicting edits occur.  
- Database maintains **data integrity and consistency**.  

---
# Chapter 3: Requirements

## 3.1 Functional Requirements

### 3.1.1 Buyer Signup and Login
As a buyer, I want to be able to create a new account and want the system to take my name, phone number, and email address. The system must validate the email address format and enforce password rules.
The system shall allow login with email and password. 


#### Success
- The buyer enters all the required fields correctly and validates the format and password strength.
- A new buyer account is created and stored in the database.
- The system should show a success message: “Account created successfully!”.
- For login, after entering the email address and password, the system verifies the credentials successfully.


#### Failure
 While creating the account:
- One or more required fields are left blank.  
- Invalid email format → *“Enter a valid email address.”*  
- Password does not meet requirements → *“Password must contain at least 8 characters and a special symbol.”*  
- Email already exists in the database → *“Email already registered. Please log in.”*

 While logging in:
- Invalid email or password → *“Incorrect email or password.”*  
- Empty fields → *“Email and password are required.”*

---

### 3.1.2 System Administrator Login
As an admin, I want to be able to log in to the system using credentials provided by the authority, which are stored in the database, so that I can securely access my admin dashboard and manage store operations.

#### Success
- Admin enters a valid email/username and password provided by the system authority.  
- System verifies credentials from the database successfully and displays **“Login successful. Welcome back!”**

#### Failure
- Admin enters incorrect credentials → *“Invalid username or password.”*  
- If the entered credentials do not exist in the database → *“Unauthorized access. Contact the system administrator.”*

---
### 3.1.3 Profile Management of Buyer
 As a buyer, I want to update my personal details such as name, phone number, address, etc, and also want to be able to delete the account.
#### Success
- Upon the buyer updating the profile, the system saves changes to the database and shows a message such as “Profile updated successfully!”. 
- After clicking on the “Delete”, the system should remove the details from the database. 
#### Failure:
- If any entered inputs are invalid in format, then the system will show “Invalid Format!”. 

---

### 3.1.4 Product Listing
As a seller/admin, I want to add new product details such as name, category, description, price, quantity, and images, and upload them to the system so that the products appear in the store and can be searched and viewed by buyers.

#### Success
- The seller/admin fills in all the required fields to post a product for sale.  
- Product data is successfully uploaded and stored in the database.  
- The uploaded image is processed and linked to the corresponding product.  
- The system displays a confirmation message such as **“Product added successfully.”**

#### Failure
- If required fields are missing, the message **“Please fill in all mandatory fields.”** is displayed.

---

### 3.1.5 Update and Delete Product Details
As a seller, I want to update the information of my published products at any time.  
I also want to remove an existing product from the system.

#### Success
- The update feature allows sellers to view and edit existing information about a product.  
  The changes are saved to the database and reflected in the system.  
- The deletion feature allows sellers to remove their listed products at any time.  
  This deletes the product information and associated order information from the database.

#### Failure
- If the database connection fails, the system notifies the user about the error.  
- If sellers try to update data with invalid information (e.g., a non-numeric value for price),  
  the changes do not occur, and the system alerts the users with the reason for failure.

---
### 3.1.6 Search and Filter Products
As a buyer, I want to view all products available in the system, search for a specific product by name or parts of the name, and also filter the items by category, price range, etc., to easily find what I need.  
I want to access all these features without creating a user account to know if my desired product is available.

#### Success
- On the homepage, all products are shown in a small card format with search and filtering options.  
- Products matching the user’s search and filter criteria are displayed.

#### Failure
- If no products match the user’s search or filter criteria, the system informs the user.  
- If fetching product information from the database fails, the system displays an error message.

---

### 3.1.7 Add Product to Shopping Cart and Checkout (Buyer)
As a buyer, I want to add my desired products to the cart, recheck, filter, and then proceed for checkout.  
I want to complete purchasing all the products in one transaction.

#### Success
- User can easily add products to the cart directly from the product listing page or the product details page.  
- User can add any available products with a single click.  
- User can update quantities of products before checking out.  
- User can remove any product they are unsure about before checkout.  
- During checkout, a summary displays the order list, shipping charges, discounts, and payment options.  
- After successful checkout, the order is confirmed via email/SMS.  
- The order information is stored in the database and viewable in the order history.

#### Failure
- If there is any issue with the server, it will show an error message.  
- If any item is out of stock, a notification such as **“Stock Out”** or **“Item currently unavailable.”** appears.  
- If the user proceeds to checkout without adding anything to the cart, a message appears: **“Your cart is empty.”**  
- If the payment gateway fails or times out, an appropriate error message appears and the process is halted.  
- In case of network interruption, unsaved cart items will be lost.

---

### 3.1.8 Order Placement and Cancellation
Users can place orders for the desired products that have already been added to the shopping cart.  
Buyers can also cancel their orders within a reasonable period — before the order is shipped for delivery.

#### Success
- The system asks the buyer to provide a delivery point using a form for manually inputting the delivery address.  
  After confirming the given location, the system navigates to the order confirmation page, showing an overview of the order, total cost, and delivery time.  
- If the buyer cancels an order before it is delivered, a confirmation message is sent to both the buyer and the administrator.  
  The order status is updated to **“Cancelled”**, and payment/inventory records are adjusted accordingly.

#### Failure
- If there are no items in the cart, the system displays:  
  **“No products selected! You may add any items to your cart and continue.”**  
- If an invalid or incomplete location is provided, the system displays:  
  **“Please type in the valid location of delivery.”**  
- If the order has already been placed and shipped, the cancellation request is rejected with:  
  **“Your order once already dispatched cannot be cancelled.”**

---

### 3.1. Manage Product Inventory (Seller)
As a seller, I want to manage my product inventory efficiently so that I can keep track of stock levels, update product details, and ensure accurate availability for buyers.

#### Success
- The seller can add new products according to their categories.  
- Each product will have its name, description, price, image, and quantity.  
- The seller can update existing product details if necessary.  
- When an item is sold, it is automatically deducted from the stock.  
- Sellers can view a summary dashboard showing total items in stock, low-stock items, and recent sales.  
- The system notifies the seller when inventory levels fall below a predefined threshold.  
- Updates and edits made by the seller are instantly visible to buyers.

#### Failure
- If required product information is missing, the system alerts the seller to fill in the mandatory fields before saving.  
- If the uploaded image does not meet file size, format, or naming rules, the system notifies the seller.  
- If the update request fails due to a technical error, the system temporarily stores the data until synchronization.  
- If a seller tries to update or delete a product with active orders, the system shows:  
  **“Cannot delete/update product.”**

---

### 3.1. Notification System
The notification system ensures that each user type receives relevant alerts and messages about their responsibilities, actions, and system events.  
Notifications can be delivered via in-app messages, email, or push notifications.

#### Success
**As a buyer, I want to receive notifications when:**
- My order is placed successfully: *“Your order #123 has been confirmed.”*  
- My order is delivered: *“Your order #123 has been delivered.”*  
- My order is canceled or returned: *“Your order #123 has been canceled/returned.”*  
- A product in my wishlist is back in stock or discounted: *“Your wishlist item ‘Fresh Apples’ is now available.”*

**As a system administrator, I want to receive notifications when:**
- Stock levels are low: *“The stock for ‘Bananas’ is below threshold.”*  
- Products are successfully added, updated, or deleted.  
- A new order is placed: *“New order #456 has been received.”*  
- Orders are delayed or returned.  
- A customer submits feedback or a complaint.  
- Reports are generated or analytics require attention.

#### Failure
- If the network is unstable, notifications may be delayed or not sent on time.  
- If a user’s notification settings are disabled, they will not receive updates.  
- If the server is under maintenance, real-time notifications might not be delivered.  
- If the system cannot connect to the email or SMS gateway, external alerts will be postponed until the service is restored.

---
### 3.1. Feedback/Rating System (Buyers and Sellers)
The system allows buyers to submit responses for purchased items by providing ratings and feedback, and enables sellers (administrators) to view, interpret, and adjust product quality based on the feedback received. This ensures improved customer satisfaction, transparency, and platform reliability.

#### Success
- Customers can rate products on a **1–5 star scale** and leave a text comment about their experience.  
- Feedback is automatically linked to verified purchases.  
- All feedback is accessible to sellers via a dashboard for analyzing ratings, comments, and trends.  
- After submission, feedback and ratings appear under product details for all users.  
- The system verifies that the buyer is a legitimate customer.  
- Feedback is stored and displayed under the relevant product.  
- The average rating of products is automatically updated.  
- Sellers can view summarized reports and analytics in their admin dashboard.

#### Failure
- If the user is not logged in → *“Please log in to give feedback.”*  
- If the user has not purchased the product → *“Only verified buyers can rate this product.”*  
- If the rating submission fails due to network issues → *“Failed to submit feedback. Please try again later.”*  
- If the seller analytics data fails to load → *“Feedback data unavailable. Please refresh or try again later.”*

#### Inputs
- Order ID (verified orders)  
- Rating value (1–5 stars)  
- Comment text (optional)

#### Outputs
- Product ratings and reviews displayed below the product.  
- Seller analytics summarizing product averages and sentiment trends.

#### Preconditions
- Customer must be signed in to an authenticated account.  
- Customer must have purchased the product prior to giving feedback.

#### Postconditions
- Ratings and feedback are stored in the database and displayed under the respective product.  
- Seller feedback can be analyzed via the dashboard to improve product quality and business insights.

#### Acceptance Criteria
**Scenario 1: Successful Feedback Submission**  
- Given that the buyer has purchased the product and is logged in, when the buyer submits a rating and comment on the product page, the system stores the feedback, displays it under the product, and updates the product’s average rating.

**Scenario 2: Viewing Feedback and Ratings**  
- Given any user visits a product page, when they scroll to the feedback section, they can view all available ratings, comments, and the product’s average score.

---

### 3.1.11 Live Chat

#### Buyer Perspective
As a buyer, I want to engage in live chat with customer support so that I can get quick assistance for my orders, payments, or product inquiries.

**Scenario 1: Initiating Live Chat**  
- **Given:** I am logged in as a buyer.  
- **When:** I open the support section.  
- **Then:** I see an option to start a live chat with customer support.

**Scenario 2: Real-Time Messaging**  
- **Given:** The chat session is active.  
- **When:** I send or receive a message.  
- **Then:** Messages appear instantly for both sides, and I get notified of new replies.

**Scenario 3: Ending Chat Session**  
- **Given:** My issue is resolved.  
- **When:** I choose to end the chat.  
- **Then:** I can close the chat window and return to the main page.

---

#### System Administrator Perspective
As a system administrator, I want to manage live chat requests from buyers so that I can assist them efficiently and maintain service quality.

**Scenario 1: Receiving Chat Requests**  
- **Given:** A buyer initiates a chat.  
- **When:** The request appears in my dashboard.  
- **Then:** I can view the buyer’s name, issue details, and accept the chat session.

**Scenario 2: Responding to Messages**  
- **Given:** The chat is active.  
- **When:** I reply to the buyer.  
- **Then:** Messages are delivered instantly and update in real time.

**Scenario 3: Closing the Conversation**  
- **Given:** The conversation is complete.  
- **When:** I end the chat session.  
- **Then:** The system logs the conversation and marks the issue as resolved.

#### Failure
- If the network connection is unstable, messages may be delayed or fail to send.  
- If notifications are disabled for either party, new messages may go unnoticed.  
- If the server is under maintenance, live chat sessions may be temporarily unavailable.  
- If the buyer’s account is invalid or deleted, the chat cannot be initiated.

---
## 3.2 Non-Functional Requirements

### 3.2.1 Performance Requirements
- **Response Time:** Within standard operating conditions, the system will support user interactions (e.g., login, product search, cart updates) within 2 seconds to provide a smooth user experience.  
- **Scalability:** The system should remain stable with up to 25% of concurrent users during peak times (e.g., promotional events).  
- **Database Performance:** Product search, filtering, and order queries should execute in under 1 second with datasets of up to 100 products.  
- **API Efficiency:** Every API developed using FastAPI in the backend will be tuned to achieve a response time of 1.5 seconds under typical load.  

### 3.2.2 Safety Requirements
- **User Data Protection:** The system must safeguard sensitive user data (names, contact details, delivery address, and payment details) against unauthorized access using secure database processes and hashed credentials.  
- **Session Safety:** Sessions will automatically expire after 10 minutes of inactivity to prevent unauthorized access.  

### 3.2.3 Security Requirements
- **User Authentication:** All users (buyers and administrators) are required to undergo secure authentication using verified email and password, with optional two-factor authentication for administrators.  
- **Authorization and Role Control:** The system should implement role-based access control (RBAC), allowing administrators to manage products, orders, and feedback, while buyers can only manage their personal accounts.  

### 3.2.4 Software Quality Attributes
- **Usability:** The user interface should be user-friendly and uniform, providing easy navigation for both customers and administrators. The goal is to achieve a 90% satisfaction rate in usability testing.  
- **Reliability:** The system should operate 99.9% of the time, excluding planned maintenance. Critical functions such as login, product search, and checkout must always remain operational.  
- **Maintainability:** The application code should be modular and well-documented, enabling developers to identify and correct issues or implement new features without disrupting other modules.  

### 3.2.5 Business Rules
- **Order Eligibility:** Only verified users with valid delivery addresses can place grocery orders.  
- **Order Modification Window:** Buyers can revise or cancel orders before shipment to ensure smooth delivery coordination.  
- **Feedback Submission:** Feedback and ratings can only be submitted by verified buyers who have purchased a product. This feedback is available through seller (admin) dashboards for analytics.  
- **Product Listing Control:** Only administrators can add, modify, or delete product listings to ensure inventory accuracy and product authenticity.  

### 3.2.6 Maintainability Requirements
- **Architecture:** The system architecture must be modular, employing microservices that can be maintained independently (e.g., authentication, product management, and order modules).  
- **Deployment:** Code updates, bug fixes, and patches should be deployable without rebooting the entire system to minimize downtime.  

### 3.2.7 Availability
- **System Availability:** The system will operate 24/7, with downtime occurring only during scheduled maintenance.  

