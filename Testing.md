# Testing Methods
During this testing phase of the FRUHB website, the team is using a combination of Pytest, w3af, and selenium to perform tests. Pytest will be used to unit test backend functions and to unit test functions that are used by the database. W3af and selenium will be used to pen test the front-end features of the website. Also, the team is following a semi-linear workflow model where there are hard objectives set every week with occasional backtracking to improve features as test cases are written. The team has adopted the waterfall test methodology as it provides a fluid yet linear set of objectives. 

Software Used:
- W3af – security and compliance testing 
- Selenium – web testing 
- PyTest – unit testing 
- CircleCI - integrated testing environment tool

## Database Testing and Backend Testing 
For testing the database helper functions and backend functionality, we used Pytest. Some of our tests were designed to fail. These Pytest files are primarily designed to test for errors in logic.

test_sql_functions.py: [test_sql_functions.py](https://github.com/NoNinjaIAm/SE-Group10/blob/main/test_sql_functions.py), test_backend_helpers.py: [test_backend_helpers.py](https://github.com/NoNinjaIAm/SE-Group10/blob/main/test_backend_helpers.py), and test_backend.py: [test_backend.py](https://github.com/NoNinjaIAm/SE-Group10/blob/main/test_backend.py) located in the main branch.

Execution image:
![image](https://github.com/NoNinjaIAm/SE-Group10/assets/95384480/82a80e0a-76f6-4f11-9e35-f01c73874762)

## User Story Test
### **Testing User Story 1: [User_Story_1](https://github.com/NoNinjaIAm/SE-Group10/blob/main/User_Story_Testing/User_Story_1.py)** 
As a user, I would like to be able to register a new Fruhb account using my email address and with my shipping address.
-	The user starts on the Home Page of the website, not logged into an account.
-	The user clicks on the profile icon on the top bar section.
-	The user clicks on the “Login” button.
-	The user is redirected to the Login page.
-	The user clicks on the “Register a new account” button.
-	The user is redirected to the Register Page.
-	The user fills out the text boxes: username, password, confirm password, shipping address, and zip code.
-	The user clicks the “Create Account” button.
-	If the user enters valid credentials, they are redirected to the Home Page and are now logged into their new account.
-	Error Scenario: If the user enters a poor password, invalid email address, or not unique username, then the user will be displayed an error message.


https://github.com/NoNinjaIAm/SE-Group10/assets/113543858/c154df60-f315-4951-a12c-c00490877241

***

### **Testing User Story 2: [User_Story_2](https://github.com/NoNinjaIAm/SE-Group10/blob/main/User_Story_Testing/User_Story_2.py)** 
As a user, I would like to be able to login to my Fruhb account.
-	The user starts on the Home Page when not logged into their account.
-	The user clicks the profile icon on the top bar of the screen.
-	The user clicks on the “Login” button and is directed to the Login Page.
-	The user types in their username/email address into the first text field and then their password into the second text field.
-	If the information is correct, the user is logged into their account and sent to the home screen.
-	Error Scenario: If the user enters credentials that are incorrect, then an error message will be displayed to the user instead of them being logged in. If the user’s account information is incorrect a certain number of times then the account will be locked.


https://github.com/NoNinjaIAm/SE-Group10/assets/113543858/693dc814-24e3-426d-8bd2-88b8e0984d60

***

### **Testing User Story 3: [User_Story_3](https://github.com/NoNinjaIAm/SE-Group10/blob/main/User_Story_Testing/User_Story_3.py)** 
As a user, I would like to be able to log out of my Fruhb account.
-	The user starts on the home page and is logged into their account.
-	The user clicks the gear icon at the top bar of the page and is sent to the Settings Page.
-	On the settings page, the user clicks the “Log Out” button.
-	The user is redirected to the home screen and is no longer logged into their account.


https://github.com/NoNinjaIAm/SE-Group10/assets/113543858/87ac83bb-39ed-4375-8f21-3d68fb7d1073
***

### **Testing User Story 4: [User_Story_4](https://github.com/NoNinjaIAm/SE-Group10/blob/main/User_Story_Testing/User_Story_4.py)** 
As a user, I would like to be able to search for a specific item that I want and add that item to my cart. 
-	The user starts on the Home Page of the website.
-	The user clicks on the search box located on the top bar of the screen.
-	The user types in the name of the item they are searching for.
-	The user clicks the search button and is directed to the search page.
-	Error Scenario: If the user’s search key doesn’t correspond to any item in the database, then the user will be given a message asking the user to try another item.
-	If the user types a valid search word, then the user will be shown related items to what they have searched for.
-	The user finds the item they want, and they press the ‘+’ button next to their item of choice to add that item to their cart. 


https://github.com/NoNinjaIAm/SE-Group10/assets/113543858/911af618-89fb-4be8-b6f1-90f289ab3a77
***

### **Testing User Story 5: [User_Story_5](https://github.com/NoNinjaIAm/SE-Group10/blob/main/User_Story_Testing/User_Story_5.py)** 
As a user, I would like to be able to edit the quantity of items in my cart as well as remove an item from my cart.
-	The user starts on the Home Page of the website (Logged into their account).
-	The user clicks on the cart icon at the top bar on the screen and is taken to the cart page.
-	On the cart page, the user can see the items they have added to their cart.
-	Alternate Scenario: If the user hasn’t added any items to their cart yet, then the user will not have anything displayed on the cart page except for a message telling the user to add an item to their cart first.
-	Beside any item in the user’s cart, there will be a text box representing the amount of the given item the user has in their cart. The user can edit the text box to change the quantity.
-	The user clicks the ‘-‘ button above any given item to completely remove the item from their cart.

https://github.com/NoNinjaIAm/SE-Group10/assets/113543858/303b2847-eb73-4ad0-8c5b-f12c55d80f6e
***

### **Testing User Story 6: [User_Story_6](https://github.com/NoNinjaIAm/SE-Group10/blob/main/User_Story_Testing/User_Story_6.py)** 
As a user, I would like to be able to purchase the items that are in my cart.
-	The user starts on the Home Page of the website (Logged into their account).
-	The user clicks on the cart icon at the top bar on the screen and is taken to the cart page.
-	The user will click on the “Proceed to Payment” button and be sent to the payment information page.
-	On the new page, the user will enter their payment information into the given text fields.
-	The user will click on the “Purchase” button and be sent to the order history page where the user can see the purchase they just made at the top of the page.
-	Error Scenario: The user will get an error message if their payment information was either invalid or if their payment couldn’t be completed for any reason. 


https://github.com/NoNinjaIAm/SE-Group10/assets/113543858/fbd4dd40-eea5-4988-99ff-abf5b1125de6

***

### **Testing User Story 7: [User_Story_7](https://github.com/NoNinjaIAm/SE-Group10/blob/main/User_Story_Testing/User_Story_7.py)** 
As a user, I want to be able to access the settings page to edit my account information.
-	The user starts on the Home Page of the website (Logged into their account).
-	The user clicks on the gear icon at the top bar on the screen and is taken to the settings page.
-	The user sees their account information with buttons next to them that say “edit.”
-	The user edits their account by clicking one of these buttons and typing their new information into the popup box.
-	Error Scenario: The user tries to change their username, password, or email into something that is invalid based on each criterion. This will result in an error message displaying.


https://github.com/NoNinjaIAm/SE-Group10/assets/113543858/3d36df8b-ba87-456d-9869-5d0669459eff

***

### **Testing User Story 8: [User_Story_8](https://github.com/NoNinjaIAm/SE-Group10/blob/main/User_Story_Testing/User_Story_8.py)** 
As a user, I want to view my order history from my previous transactions.
-	The user starts on the Home Page of the website (Logged into their account).
-	The user clicks on the “Order History” button on the front page of the website and is redirected to the order history page.
-	The user can see a list of their previous transactions on the order history page, and they can scroll down and view older transactions. The user can also directly see exactly what they bought from those transactions and how much they spent.
-	Alternate Scenario: If the user has not made any transactions with the account they are currently using, then nothing will display on the page except a message letting the user know that their history is empty.

https://github.com/NoNinjaIAm/SE-Group10/assets/113543858/223a53f1-c3dc-4514-9d54-0ae079535924

***

### **Testing User Story 9: [User_Story_9](https://github.com/NoNinjaIAm/SE-Group10/blob/main/User_Story_Testing/User_Story_9.py)** 
As a user, I would like to be able to have the option to delete my account.
-	The user starts on the Home Page of the website (Logged into their account).
-	The user clicks on the gear icon at the top bar on the screen and is taken to the settings page.
-	The user clicks on the “DELETE ACCOUNT” button then their account is deleted.

***

### **Testing User Story 10: [User_Story_10](https://github.com/NoNinjaIAm/SE-Group10/blob/main/User_Story_Testing/User_Story_10.py)** 
As a user, I want to have the option to delete my account if I choose too.
-	The user starts on the Home Page of the website (Logged into their account).
-	The user clicks on the gear icon at the top bar on the screen and is taken to the settings page.
-	The user clicks on the “Delete Account” button and is then shown a message asking them to reenter their account password followed by a text box.
-	When the user reenters their password, they are redirected to the home page after their account has successfully been deleted.
-	Error Scenario: If the user does not enter the correct password, the user will be displayed an error message, and they will not be allowed to delete their account.


Video for 9 and 10: 

https://github.com/NoNinjaIAm/SE-Group10/assets/113543858/083d8255-9c23-4e85-bc84-323fa3529c4d


### **Testing User Story 11: [User_Story_11](https://github.com/NoNinjaIAm/SE-Group10/blob/main/User_Story_Testing/User_Story_11.py)**

As a admin, I would like to block users and approve requests
-	The admin logs into their admin account.
-       The admin can view all of the accounts on user page.
-       The user can directly block or approve requests through this screen.


https://github.com/NoNinjaIAm/SE-Group10/assets/113543858/5c2893de-3386-4ac0-86d7-81ccd7657d35


