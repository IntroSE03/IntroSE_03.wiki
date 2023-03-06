# User Stories

## Customer User Stories  
Login  
Create Account  
Browse  
Add to cart  
Update Account  
Check out  
Choose Payment method  
Admin User Stories  
Disable a customer or seller account  
Delete a customer or seller account  
Field customer complaints  
Approve product listings  
Seller User Stories  
Create a product listing  
Upload product photos  
Update product info  
Delete products  
Be notified of sales orders  



## User Story 1  
As a customer, I want to login to my <PROJECT> account.  
Acceptance Criteria:  
**Scenario 1:**  
	- Given the customer has accessed the login page  
	- And the customer has a <PROJECT> account  
	- And the customer has provided valid input for the entry fields  
	- When the customer enters their correct username and password  
	- Then the website should redirect the customer to the account page that displays the account information associated with the customer.  
**Scenario 2:**  
	- Given the customer has accessed the login page  
	- And the customer does not have a <PROJECT> account  
	- When the customer clicks the link to create an account  
	- Then the website will redirect the customer to a registration page  
	- Where the customer can fill out their account information  
	- That will be used to create their new customer account  
## User Story 2  
As a customer, I want to know when I have entered my account information incorrectly so that I can attempt to login again or to recover my account   information or change my password if needed.  
Acceptance Criteria:  
**Scenario 1:**  
	- Given the customer has accessed the login page  
	- And the customer has a <PROJECT> account  
	- And the customer enters incorrect account information  
	- Then the login page will display a bold and red message at the top of the login entry fields  
	- that reads “Username or Password Incorrect”  
	- And the customer will be provided a link to recover their account information  
	- Then the website should send a link to the associated account email  
	- That will contain a link to the change password page  
	- That will accept customer input  
	- And update the password information of that customer’s account to the new input  
## User Story 3  
As a customer, I want to browse available products for sale.  
Acceptance Criteria:  
**Scenario 1:**  
	- Given the customer has accessed the shop page  
	- And the customer does not have a <PROJECT> account  
	- Then the page will display the product information for the products with the highest sales values.  
**Scenario 2:**  
	- Given the customer has accessed the shop page  
	- And the customer does not have a <PROJECT> account  
	- Then the page will display the product information for products that are related to the customer’s previous order history.  
## User Story 4  
As a customer, I want to search for a specific type of product for sale.  
Acceptance Criteria:  
**Scenario 1:**  
	- Given the customer has accessed the shop page  
	- When the customer enters information into the search field  
	- Then the page will display the product information for the products related to the entered information.  
## User Story 5  
As a customer, I want to add products to my cart.  
Acceptance Criteria:  
**Scenario 1:**  
	- Given the customer has accessed the shop page  
	- And has clicked a product lick that has redirected the customer to a product information page  
	- And the customer has a <PROJECT> account  
	- When the customer clicks the button that reads “Add to Cart”  
	- Then the website should add the product information to the cart page that is associated with the customer’s account.  
## User Story 6  
As a customer, I want to be able to be able to navigate to a settings page so that I can manage my personal information.  
Acceptance Criteria:  
**Scenario 1:**  
	- Given the customer has a <PROJECT> account  
	- And the customer is logged in  
	- When the customer clicks the settings link  
	- Then the website will redirect the customer to the settings page  
**Scenario 2:**  
	- Given the customer is logged in to their <PROJECT> account  
	- And the customer is on the settings page  
	- When the customer clicks the option to edit enters new personal information and clicks save   
        - Then the app will display a message saying that “all changes have been saved.”  
## User Story 7  
As an admin, I want to approve/deny a product listing.  
Acceptance Criteria:  
**Scenario 1:**  
	Given the admin has logged in  
	And the seller has submitted a product listing  
	When the admin selects a pending product listing  
	Then the product details are displayed  
	When the admin clicks the button to approve the listing  
	Then the listing will be unsuspended  
	And added to the listings available to customers  
	And a message is sent to the seller announcing the product approval  
**Scenario 2:**  
	Given the admin has logged in  
	And the seller has submitted a product listing  
	When the admin selects a pending product listing  
	Then the product details are displayed  
	When the admin clicks the button to deny the listing  
	Then the listing remains suspended  
	And a message is sent to the seller announcing the product denial  
## User Story 8  
As a seller, I want to add a listing for a product to the <PROJECT>  
Acceptance Criteria:  
**Scenario 1:**  
        Given the seller has logged in  
        When the seller selects to add a new listing  
        Then the <PROJECT> will redirect to an entry form  
        When the seller enters product information  
        Then the <PROJECT> will record the information to the database  
        Then a message is displayed to the seller that confirms listing addition  
        And a message is displayed to the seller says the product is pending review  

