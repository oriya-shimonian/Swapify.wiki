# Swapify – Use Case Documentation

## Use Case: Browse Products

**Brief Description:**
This use case involves guests or users browsing the list of available products in the Swapify platform.

**Actors:** Guest, User, Database

**Preconditions:**

* The user is on the homepage or product listing page.

**Basic Flow:**

1. The system loads a list of available products from the database, sorted by creation date.
2. The user can scroll, filter, and search products.
3. When a product is clicked, the system displays its full details.

**Alternate Flow:** None

**Exception Flows:**

* If there are no products in the database, the system displays a message indicating no available items.

**Post Conditions:**

* The user successfully browses the available products.
* The user may choose to register, log in, or view a product in detail.

---

## Use Case: View Product Details

**Brief Description:**
This use case involves a guest or user viewing detailed information about a specific product.

**Actors:** Guest, User, Database

**Preconditions:**

* The user has selected a product from the product list.

**Basic Flow:**

1. The system loads the selected product's full details from the database.
2. Details include title, description, images, category, subcategory, condition, location, and availability.

**Alternate Flow:** None

**Exception Flows:**

* If the product no longer exists or was removed, the system displays an error message.

**Post Conditions:**

* The user can take further action (e.g., send exchange request, log in, or return to browsing).

---

## Use Case: Register

**Brief Description:**
This use case involves a guest creating a new account on Swapify.

**Actors:** Guest, Database

**Preconditions:**

* The guest is on the registration page.

**Basic Flow:**

1. The guest fills out the registration form (name, email, password).
2. The system validates the data.
3. A new user record is created in the database.
4. The user is logged in automatically.

**Alternate Flow:** None

**Exception Flows:**

* If the email is already in use, the system prompts the user to try logging in.
* If input is invalid, the system shows appropriate error messages.

**Post Conditions:**

* A new user account is created.
* The user is logged into the system.

---

## Use Case: Login

**Brief Description:**
This use case involves a registered user logging into the system.

**Actors:** Guest, Database

**Preconditions:**

* The user is on the login page.

**Basic Flow:**

1. The user enters credentials.
2. The system validates them against stored records.
3. If valid, the user is granted access.

**Alternate Flow:** None

**Exception Flows:**

* If the credentials are invalid, the system shows an error message.

**Post Conditions:**

* The user is authenticated and redirected to their dashboard or the homepage.

---

## Use Case: Add Product

**Brief Description:**
This use case involves a logged-in user adding a new product to the platform.

**Actors:** User, Database

**Preconditions:**

* The user is authenticated.

**Basic Flow:**

1. The user fills in product details and uploads an image.
2. The system validates input and saves the product in the database.

**Alternate Flow:** None

**Exception Flows:**

* If required fields are missing or image upload fails, the system prompts the user.

**Post Conditions:**

* A new product is added to the user's inventory.

---

## Use Case: Edit Product

**Brief Description:**
This use case involves a user modifying the details of an existing product.

**Actors:** User, Database

**Preconditions:**

* The user is authenticated and owns the product.

**Basic Flow:**

1. The user opens the edit page, makes changes, and submits.
2. The system updates the product's record.

**Alternate Flow:** None

**Exception Flows:**

* If the product no longer exists or the user is not the owner, access is denied.

**Post Conditions:**

* The product is updated in the database.

---

## Use Case: Delete Product

**Brief Description:**
This use case involves a user deleting one of their own products.

**Actors:** User, Database

**Preconditions:**

* The user is authenticated and owns the product.

**Basic Flow:**

1. The user clicks delete.
2. The system asks for confirmation.
3. Upon confirmation, the product is removed from the database.

**Alternate Flow:** None

**Exception Flows:**

* If the product is part of an active exchange, deletion is blocked.

**Post Conditions:**

* The product is deleted if conditions allow.

---

## Use Case: Send Exchange Request

**Brief Description:**
This use case involves a registered user initiating a swap request with another user's product.

**Actors:** User, Database

**Preconditions:**

* The user is authenticated.
* The user has at least one available product.
* The selected product is available.

**Basic Flow:**

1. The user selects a product to request.
2. The system displays available products the user can offer.
3. The user selects up to 4 items to offer and submits the request.
4. The system stores the request with status "Pending" and notifies the recipient.

**Alternate Flow:** None

**Exception Flows:**

* If the offered or requested product is unavailable, the request is blocked.

**Post Conditions:**

* A pending exchange request is created.
* Recipient is notified.

---

## Use Case: View Received Requests

**Brief Description:**
This use case allows users to view swap requests received for their products.

**Actors:** User, Database

**Preconditions:**

* The user is authenticated.

**Basic Flow:**

1. The system retrieves exchange requests targeting the user's products.
2. Requests are grouped by product and shown to the user.

**Alternate Flow:** None

**Exception Flows:** None

**Post Conditions:**

* The user can view and take action on incoming requests.

---

## Use Case: Approve Exchange

**Brief Description:**
This use case involves a user approving a specific swap offer.

**Actors:** User, Database

**Preconditions:**

* The request is in "Pending" state.
* All products involved are still available.

**Basic Flow:**

1. The user selects a request and clicks "Approve".
2. The system marks the request as "Approved".
3. All involved products are marked as "Exchanged".
4. A new chat is created between the users for coordination.

**Alternate Flow:** None

**Exception Flows:**

* If any involved product is unavailable, the approval is blocked.

**Post Conditions:**

* The exchange is approved and recorded.
* Users can continue communication via chat.

---

## Use Case: Reject Exchange

**Brief Description:**
This use case involves a user rejecting an incoming swap offer for one of their products.

**Actors:** User, Database

**Preconditions:**

* The user is authenticated.
* The user has received a swap request.

**Basic Flow:**

1. The user views received requests.
2. The user clicks "Reject" on a specific offer.
3. The system updates the status of the request to "Rejected".
4. A notification is sent to the sender.

**Alternate Flow:** None

**Exception Flows:**

* If the request was already processed (approved/rejected), the action is blocked.

**Post Conditions:**

* The request is marked as rejected.
* The sender is informed.

---

## Use Case: Chat with Other Users

**Brief Description:**
This use case allows users to communicate with each other after an exchange is approved.

**Actors:** User, Database

**Preconditions:**

* An exchange has been approved between two users.

**Basic Flow:**

1. The system creates a chat room linked to the approved request.
2. Each user can send and receive messages.
3. Messages are stored and shown in real-time.

**Alternate Flow:** None

**Exception Flows:**

* If one user is banned or unavailable, messaging may be disabled.

**Post Conditions:**

* Users can coordinate details of the swap.

---

## Use Case: Upload Product Image

**Brief Description:**
This use case allows a user to upload an image when adding or editing a product.

**Actors:** User, Database

**Preconditions:**

* The user is authenticated.

**Basic Flow:**

1. The user selects or drags an image into the form.
2. The image is compressed and previewed.
3. Upon submission, the image is stored with the product.

**Alternate Flow:** None

**Exception Flows:**

* If the image exceeds size limits or is in an unsupported format, an error is shown.

**Post Conditions:**

* The image is stored and linked to the product.

---

## Use Case: Use AI to Fill Product Info

**Brief Description:**
This use case involves using an AI service to autofill product fields based on an image.

**Actors:** User, AI Image API

**Preconditions:**

* The user has uploaded a valid image.

**Basic Flow:**

1. The user clicks "Autofill".
2. The system sends the image to the AI API.
3. The API returns suggested data.
4. The form is populated accordingly.

**Alternate Flow:** None

**Exception Flows:**

* If the API call fails, an error message is displayed.

**Post Conditions:**

* Product fields are auto-filled and editable.

---

## Use Case: Search Product Info by Name

**Brief Description:**
This use case allows the user to get product information using an external search API.

**Actors:** User, SERP API

**Preconditions:**

* The user enters a product name in the form.

**Basic Flow:**

1. The user clicks "Search Info by Name".
2. The system sends a query to the SERP API.
3. The API returns structured product details.
4. The system displays the results in the form.

**Alternate Flow:** None

**Exception Flows:**

* If no data is returned or the query fails, an error is shown.

**Post Conditions:**

* Product fields are updated with suggested info.

---

## Use Case: View Notifications

**Brief Description:**
This use case involves viewing notifications for user-related events (e.g., new request, approval).

**Actors:** User, Database

**Preconditions:**

* The user is logged in.

**Basic Flow:**

1. The system retrieves recent notifications.
2. The user opens the notification panel or full page.
3. Notifications are shown with details and links.

**Alternate Flow:** None

**Exception Flows:** None

**Post Conditions:**

* Notifications are marked as read.
* User is informed of relevant events.

---

## Use Case: Update Profile

**Brief Description:**
This use case involves a user updating personal information in their account.

**Actors:** User, Database

**Preconditions:**

* The user is logged in.

**Basic Flow:**

1. The user navigates to their profile settings.
2. The user edits details like name, location, and profile picture.
3. The system validates and saves the changes.

**Alternate Flow:** None

**Exception Flows:**

* Invalid input or upload error triggers a message.

**Post Conditions:**

* Profile information is updated.

---

## Use Case: Logout

**Brief Description:**
This use case involves a user logging out of their account.

**Actors:** User

**Preconditions:**

* The user is authenticated.

**Basic Flow:**

1. The user clicks "Logout".
2. The session is cleared.
3. The user is redirected to the homepage.

**Alternate Flow:** None

**Exception Flows:** None

**Post Conditions:**

* The session is terminated.
* The user is considered logged out.

---

## Use Case: Manage Users

**Brief Description:**
This use case involves the admin viewing, banning, unbanning, and deleting user accounts.

**Actors:** Admin, Database

**Preconditions:**

* The admin is authenticated and authorized.

**Basic Flow:**

1. The admin opens the user management page.
2. The system displays a list of users with actions.
3. The admin selects one or more users and performs actions.

**Alternate Flow:** None

**Exception Flows:**

* Unauthorized access is blocked.

**Post Conditions:**

* Selected users are updated accordingly (banned, deleted, etc.).

---

## Use Case: View Statistics

**Brief Description:**
This use case allows the admin to view platform-wide statistics (users, products, requests).

**Actors:** Admin, Database

**Preconditions:**

* The admin is logged in.

**Basic Flow:**

1. The admin opens the statistics dashboard.
2. The system retrieves and displays metrics in graphs/cards.

**Alternate Flow:** None

**Exception Flows:**

* If the database fails to respond, an error is shown.

**Post Conditions:**

* Admin reviews platform metrics.

---

## Use Case: Manage Categories

**Brief Description:**
This use case involves the admin creating, editing, or removing product categories/subcategories.

**Actors:** Admin, Database

**Preconditions:**

* The admin is authenticated.

**Basic Flow:**

1. The admin opens the category manager.
2. Categories and subcategories are listed.
3. Admin adds, edits, or removes items.

**Alternate Flow:** None

**Exception Flows:**

* If a category is in use, deletion may be restricted.

**Post Conditions:**

* Categories are updated in the system.

---

## Use Case: Manage Meeting Locations

**Brief Description:**
This use case allows the admin to define preset meeting locations.

**Actors:** Admin, Database

**Preconditions:**

* Admin is authenticated.

**Basic Flow:**

1. Admin opens the location manager.
2. Adds/edits/removes location records.

**Alternate Flow:** None

**Exception Flows:**

* If location is in use in a confirmed exchange, deletion is restricted.

**Post Conditions:**

* Preset meeting points are updated.

---

## Use Case: Manage Contact Messages

**Brief Description:**
This use case allows the admin to view and manage contact form submissions.

**Actors:** Admin, Database

**Preconditions:**

* The admin is logged in.

**Basic Flow:**

1. The admin views the list of messages.
2. Each message can be read, responded to, or flagged.

**Alternate Flow:** None

**Exception Flows:** None

**Post Conditions:**

* Messages are marked as reviewed or handled.

---

## Use Case: View Audit Logs

**Brief Description:**
This use case allows the admin to track actions across the system for accountability.

**Actors:** Admin, Database

**Preconditions:**

* Admin is authenticated.

**Basic Flow:**

1. The admin opens the audit log page.
2. The system loads recent actions sorted by date.
3. Admin filters or searches logs.

**Alternate Flow:** None

**Exception Flows:**

* If logs cannot be loaded, a message is displayed.

**Post Conditions:**

* Admin sees the history of operations.

---
