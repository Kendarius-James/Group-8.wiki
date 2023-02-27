
# Login

* High Priority

* High Risk

* Core Feature

## User Story 1-

Users will be able to log in to the website.

**Acceptance criteria:**

* Scenario 1:
If the user tries to log in with an email that does not exist, a yellow warning will appear next to the email box.

* Scenario 2: 
If the user uses the correct credentials to log in, a prompt will appear saying “Login Successful.”

* Scenario 3:
If the user enters an incorrect password, a prompt will show saying "The password does not match with the account. Please try again."

**Task Breakdown**

* Task 1: 
Create a frontend for the login page. 

* Task 2:
Create a function that traverses the database to check for correct/existing credentials. 

* Task 3:
Create an output function that outputs the error prompts for incorrect/nonexistent credentials and successful prompts for correct/existing credentials.

## User Story 2-

When the user is creating the account, they will input their email, password, shipping address, and phone number.

**Acceptance criteria:**

* Scenario 1:
A regular user will only need to enter the basic information required and proceed to the website.

* Scenario 2:
A seller will need to enter their company name instead of a username and a company description.

* Scenario 3: 
If the password is not 8 characters long upon creation, a yellow warning will appear next to the password box.

* Scenario 4: 
If there is an empty box upon creation, a yellow warning will appear next to the password box.

**Task Breakdown**

* Task 1:
Create frontend for account creation. 

* Task 2: 
Create a function that makes and stores user info into a database according to the role that they have selected. 

* Task 3:
Create an output function to output error and success messages to the user. Make sure the error and success messages pertain to the role that they have chosen. 

## User Story 3-

Each account will be assigned a role. These roles are user, seller, or admin.

**Acceptance criteria:**

* Scenario 1:
The user could choose to be a user or seller. The admin role will be an account that was already registered in the system. 

**Task Breakdown**

* Task 1:
The options to choose a role will be in the create account frontend page. 

* Task 2:
Create a function that traverses the database and determines whether the account qualifies as an admin account. 

* Task 3: 
Create an output function to output the options pertaining to the chosen roles. 

## User Story 4-

The user should be able to recover a forgotten password using their email. Users will be given a “Forgot Password?” option on the login page. 

**Acceptance criteria:**

* Scenario 1:
If the user was to choose the “Forgot Password?” option, they will be asked to enter their email.

* Scenario 2: 
If the user enters an invalid email, an error prompt will appear. 

* Scenario 3:
If the user enters a valid email, a link to recover password will be sent to their email and they will be shown the prompt "An email has been sent."

**Task Breakdown**

* Task 1:
Create frontend for the "Forgot Password?" page. 

* Task 2:
Have the function check for existing account information in the database. 

* Task 3:
Create an output function to output error or success messages to the user. 

* Task 4:
Create a function to send a "Recover Password" email to the user. 

## User Story 5-

The user will be given a “Create Account” option on the login page. They could use this option to create a new account.

**Acceptance criteria:**

* Scenario 1:
If the user was to choose the “Create Account” option, they would be asked what role their account would be and proceed from there.

**Task Breakdown**

* Task 1:
Make sure the role select menu appears during the account creation process. 

* Task 2: 
Make sure the “Create Account” option appears on the login page. 

* Task 3:
Create a function that outputs the create account process when selected and inputs the account information into the database. 

## User Story 6-

Users will be able to change their account information using the “Change Information” option upon login.

**Acceptance criteria:**

* Scenario 1:
If the user chooses the “Change Information” option with the “User” role, they will be given three choices: Change Password, Change Phone Number, or Change Shipping Address.

* Scenario 2:
If the user chooses the “Change Information” option with the “Seller” role, they will be given four choices: Change Password, Change Phone Number, Change Shipping Address, or Change Company Description.

**Task Breakdown**

* Task 1:
Create a frontend for the page upon login. 

* Task 2:
Make a changeInfo() function to output the options for the users upon entering. 

* Task 3:
Make sure the function has error prompts in the case that an invalid credential has been entered. 

* Task 4: 
Make sure the function also has success prompts upon entering valid credentials. 




# Create Listing

* High Priority

* Medium Risk

* Seller Feature

## User Story 7-

Users with the “Seller” role will be given a “Create Listing” option. The seller will be prompted to enter a photo, description, quantity, price, category, and visibility of the listing.

**Acceptance criteria:**

* Scenario 1:
If the user successfully enters all of the options, a prompt will show saying “Listing Successful.”

* Scenario 2:
If the user unsuccessfully follows the required criteria, a warning appears next to the required criteria.

**Task Breakdown**

* Task 1: Create backend for verifying that user is a seller role. 

* Task 2: Create a function that asks for and stores all of product descriptions needed. 

* Task 3: Create an output function to output error and success messages to the seller. Make sure the error message shows if all the data is not entered and a success message shows if the posting is successful.

* Task 4: Create frontend for create listing button creation. 

## User Story 8-
Users with the “Seller” role will be given a “Delete Listing” option. If the user chooses the option, a prompt will appear asking “Are you sure you would like to delete this listing?”

**Acceptance criteria:**

* Scenario 1:
If the user chooses the “Yes” option, the listing will be deleted.

* Scenario 2:
 If the user chooses the “No” option, the listing will stay and the user will be brought back to the listing page.

**Task Breakdown**

* Task 1: Create frontend for delete listing button creation. 

* Task 2: Create an output function to verify if seller wants to delete listing. Have a function and output message corresponding to the seller’s option.

* Task 3: Create backend for verifying that listing exists.

## User Story 9-
Users with the “Seller” role will be given an “Edit Listing” option. There will be six options. They will be “Edit Photo”,” Edit Description”,” Edit Quantity”,” Edit Price”,” Edit Category”, and ”Edit Visibility.” If the user chooses to edit any of the options, they will not be able to leave anything empty.


**Acceptance criteria:**

* Scenario 1:
If the user tries to leave an empty box, a yellow warning will appear next to the empty box.

* Scenario 2: 
If the user successfully edits the listing, a prompt will show saying “Edit Successful.”

**Task Breakdown**

* Task 1: Create frontend for edit listing button creation. 

* Task 2: Create an output function to verify if seller wants to delete listing. Have a function and output message corresponding to the seller’s option.

* Task 3: Create backend for verifying that listing exists.

* Task 4: Create a function to output a list of options the seller can choose from

* Task 5: Create frontend for all 6 options the seller has to edit. 

* Task 6: Create an output function to verify the seller has filled out all the boxes; output an error message if they haven’t.

## User Story 10-
Users with the “Seller” role will have the “View Listings” option.

**Acceptance criteria:**

* Scenario 1:
If the user chooses the option, they will be able to see all of their listings as well as edit or delete them. 

* Scenario 2: 
If any of the listings are out of stock, they will be shown at a lower opacity.

**Task Breakdown**

* Task 1: Create frontend for view listings button creation. 

* Task 2: Create an output function to show the current listings the seller has. 

* Task 3: Create a backend for verifying that the user is a seller.

* Task 4: Create a function to keep track of how many items are in stock.



# Add to Cart


* High Priority

* Low Risk

* Buyer Feature

## User Story 11-
Users with the “User” role will be given the “Add to Cart” option under a listing. If the user chooses the option, a prompt will appear asking “Are you sure you would like to add this to the cart?” They will be able to choose the amount they would like to add.

**Acceptance criteria:**

* Scenario 1:
If the user chooses the “Yes” option, the listing will be added to their cart. A prompt will show saying “Successfully Added to Cart.”

* Scenario 2:
If the user chooses the “No” option, the listing will not be added. A prompt will show saying “Understood.”

**Task Breakdown**

* Task 1: Create frontend for add to cart button creation. 

* Task 2: Create an output function to verify if buyer wants to add listing to their cart and how many of that item to their cart.

## User Story 12-
Users with the “User” role will be given the “View Cart” option. If the user chooses the option, they will be shown every listing that they added to their cart as well as the quantity of each. If the cart is empty, a prompt will show saying “Cart is empty.”

**Acceptance Criteria:**

* Scenario 1:
Users will be able to see the listings in their cart after choosing the option. 

**Task Breakdown**

* Task 1: Create frontend for view cart button creation. 

* Task 2: Create a function to show the users the items in their cart; will show an error message if the cart is empty.

## User Story 13-
Users with the “User” role will be given the “Remove From Cart” option. They will be given the option to choose the quantity they would like to remove. When they choose the option, a prompt will show asking “Are you sure you would like to remove this from the cart?”

**Acceptance Criteria:**

* Scenario 1:
If the user chooses the “Yes” option, a prompt will show saying “Removal Successful.”

* Scenario 2:
If the user chooses the “No” option, a prompt will show saying “Understood.”

**Task Breakdown**
* Task 1: create function to search cart database for item to be removed and remove
* Task 2: create interactive frontend UI for removal


# Checkout

* High Priority

* High Risk

* Buyer Feature

## User Story 14-
Users with items in their cart will have the “Checkout” option. If they choose the option, they will be asked “Are you sure you would like to check out?”

**Acceptance Criteria:**

* Scenario 1:
If the user chooses the “Continue Shopping” option, the prompt will disappear and the user will be brought back to the listings page. 

* Scenario 2: 
If the user chooses the “Checkout” option, the prompt will disappear and the user will be brought to the checkout page. The checkout page will show the listings in the cart, the quantity of each listing, and the total cost.

**Task Breakdown**
* Task 1: Backend for checking out
* Task 2: Frontend for continue shopping and checkout option

## User Story 15-
Upon checking out, users will be asked for their payment information. 

**Acceptance Criteria:**

* Scenario 1:
If the user inputs an invalid payment method, a warning will show saying “Warning: Invalid Payment Method.”

* Scenario 2:
If the user inputs a valid payment method, a prompt will show saying “Purchase Successful.”

**Task Breakdown**
* Task 1: Backend for secure payment processing using django library
* Task 2: Payment processing will indicate if payment is valid with Django library

## User Story 16-
Upon entering the checkout page, users will be given four options. They are “Edit Quantity”,” Delete Item”,” Exit”, and “Checkout.”

**Acceptance Criteria:**

* Scenario 1:
If the user chooses the “Edit Quantity” option, they will be able to edit the quantity of the item in their cart.

* Scenario 2:
If the user chooses the “Delete Item” option, they will be able to delete the item from the cart after being given a warning. The warning will ask if they are sure.

* Scenario 3: 
If the user chooses the “Exit” option, they will be brought back to the shop.

* Scenario 4:
If the user chooses the “Checkout” option, they will be asked to enter their payment method before checking out the items in the cart.

**Task Breakdown**
* Task 1: Edit quantity option will edit amount of an item stored in cart database
* Task 2: Delete item will remove the item from the cart database by calling removeItem()
* Task 3: Frontend for UI



# Search for Item

* Medium Priority

* Low Risk

* Core Feature

## User Story 17-
Upon logging in, the user will be able to use the "Search" option to search for any specific listings they may be looking for. They will be able to search by name or category. After the search is complete, an option to sort items will show.

**Acceptance Criteria:**

* Scenario 1:
If the user searches for something that does not exist, a prompt will say, "This item does not exist."

* Scenario 2: 
If the search exists, all of the listings matching the search will show.

* Scenario 3:
If the user chooses the "Sort" option after searching, a prompt will show. The options on the prompt will be sorted by price, date posted, rating, etc.


**Task Breakdown**
* Task 1: Create search function to search through items by category and similar name
* Task 2: Create sort function to sort elements by price, rating, high to low.

# Compare Item

* Low Priority

* Low Risk

* Buyer Feature

## User Story 18-
Users will have the option to compare the item they are looking at with another item. They will be able to see the two items side by side. They will be able to see the compared prices, ratings, etc.

**Acceptance Criteria:**

* Scenario 1:
If the user chooses the "Compare" option, the "Search" option will appear. 

**Task Breakdown**
* Task 1: Create two text inputs for searching listings.
* Task 2: Using the data from the input fields, search the database and compare the two specified listings.
* Task 3: Display the data from the database in table form on the website.


# Return

* High Priority

* High Risk

* Buyer Feature

## User Story 19-
Users will be able to return any item that they have purchased within 14 days of the purchase. They can do this through the "Return Listing" option.

**Acceptance Criteria:**

* Scenario 1:
If the user chooses the "Return Listing" option, a prompt will show asking "Are you sure?" with the options "Yes" and "No."

* Scenario 2:
If the user chooses the "Yes" option, they will be brought to the return policy and return screen.

**Task Breakdown**
* Task 1: Create page for return listing in the order page.
* Task 2: Create popup when the user click return listing on the order page, that have the options "Yes" and "No."
* Task 3: Create status page under return listing page in the order page.


# Report Listing

* Medium Priority

* High Risk

* Core Feature

## User Story 20-
Users will be able to report any suspicious accounts that may appear on the website. There will be a report button next to the account they would like to report. Any reported accounts will be added to a reported accounts list.

**Acceptance Criteria:**

* Scenario 1: 
If the user chooses to report an account, a prompt will appear asking for the reason.

* Scenario 2: 
If the user enters a reason and clicks on the report button again, the account will be successfully reported. 

**Task Breakdown**
* Task 1: In the account page, create a report button for buyer accounts and seller accounts.
* Task 2: Make a popup page, where the user input the reason why they are reporting the account.
* Task 3: Add the account to the list of reported accounts


# View Report List

* Medium Priority

* Low Risk 

* Admin Feature

## User Story 21-
Admins will be able to view a list of reported accounts. There will be an option to do so at the admin main menu. The list will show how many times an account has been reported. There will also be a block option next to the accounts. 

**Acceptance Criteria:**

* Scenario 1: 
If the admin clicks on the "View Reported Accounts" option, they will be brought to the reported accounts list. 

* Scenario 2:
If the admin clicks on the block account button, a prompt will show asking "Are you sure?" The admin will have the choice of "Yes" or "No."

**Task Breakdown**
* Task 1: Create a page for the list of reported accounts.
* Task 2: Create buttons to block and remove report from account.
* Task 3: Create a popup with the phrase "Are you sure?" with a choice of "Yes" or "No."
* Task 4: Create a list of blocked accounts in the admin menu.

# Approve/Block Account

* Medium Priority

* High Risk

* Admin Feature

## User Story 22-
An admin will have the option to view a "New Accounts" list. On the list, the admin can choose whether to approve the new accounts or block them.

**Acceptance Criteria:**

* Scenario 1: 
If the admin chooses the "New Accounts" option in the admin main menu, they will be brought to the "New Accounts" list.

* Scenario 2:
If the admin chooses the approve button next to the account name, the account will be given permission to continue. 

* Scenario 3:
If the admin chooses the block button, the account will be unable to enter the website.

**Task Breakdown**
* Task 1: Create a "New Accounts" page in the admin main menu.
* Task 2: Create buttons for approve and block for the accounts.
* Task 3: Notify the account if it was approved or blocked.