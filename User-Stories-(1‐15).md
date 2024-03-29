[Acceptance Tests](file:///C:/Users/jeffe/OneDrive/Documents/Intro%20to%20SE%202024/Sprint%203/Acceptance%20Tests.pdf)

**User Story 1:** 

User Registration:
When the user connects to the website, they will be greeted by the signup, login page. New users that have never registered on the site before can click on the signup button and register for the website. Upon clicking the signup button, the user will be directed to a page with the user registration form. After filling out all of the form, the system will take the information and save it securely, user will not be granted account access until their account have been verified.

**User Story 2:** 

Buyer Add to Cart:
Buyer will have already logged in and accessed a book they have either searched or browsed. On the book specific page, and only this page, the user will see all information related to the book including its seller and comments. Buyers will choose to add to cart. This will pass to the user specific database to store this in their specific cart under their account. The cart item at the top of the page will increase by one, but the page will remain the same from the buyer point of view. Buyer can then proceed to their cart or return to shopping.

**User Story 3:**

Seller Add Item:
Upon logging into the website, the seller will be greeted with the basic homepage main menu. The seller will select the menu option to access their user specific inventory. Upon this selection they will be redirected to the book management page. This pass offers them the choice to select to add a book. They will enter all of the book details (Title, Author, ISBN) and submit this. This data will be passed to the database specific for inventory where it will be listed in the system. The request to list an item will be sent to admin for approval. If book was successfully listed the seller will be redirected to the homepage with a success message at the top of the page. If the book information is invalid to list, there will an error message and they will remain on the add book page.

**User Story 4:**

Admin Verify New User:
Admin will have gone through the user login process to be directed to their specific homepage. There will be pending tabs to choose from for their administration, one of which will be to approve or disapprove user (seller, buyer, or admin) registration request. Rather a user chooses to approve or disapprove a user, they will be able to view all user information to verify they are allowed the requested roll. Should admin authorize the user, their authentication will be pushed to the database to store user information, and an approval email will be sent to the user with granted access. Should admin deny new user, they will have the option to block user with specific email.

**User Story 5:**

User Login:
Existing users will start on the website launch page and choose to sign in out of the options to log in or register. They will enter their username and password at the same time, which will be pushed to the user database to find a match. If the user data is correct and found, the log in will be successful and the user will be redirected to their specific homepage depending on the user type. Should user data not be found, the login will fail and the user will remain on the log in page with an error message stating "Username or password incorrect". It will be up to the user to correct their error.

**User Story 6:**

Buyer Search Items:
Buyer will have already logged in and be on the homepage. The buyer will request to search using the search tab on the main menu and can search a book by title, author, or ISBN. If the data is valid and found, the buyer will be searched in the specific inventory database, and all found titles with their different sellers will be displayed on the page the buyer will be redirected to. Should the book not be found the buyer will be redirected to a blank page.

**User Story 7:**

Seller Sell Item:
Seller will sign in and be directed to their specific homepage. They will have already added items to sell in order to be able to execute this functionality. A tab will notify them that they have a request from a buyer to purchase an item that they are selling. Admin would have already authorized the purchase request before it reaches the seller. Seller can either accept or decline the request. Should the seller accept this request they will see all shipping information and payment method. Upon shipping, they notify the buyer's email that the purchase has been accepted and item is on the way.

**User Story 8:**

Seller Contact Buyer:
Seller will have already logged in and can access their sold items. Connected to each item will be the associated buyer and their email address for contact. The seller can select the buyer username and be redirected to a page where they can draft the buyer a message. There is no admin authorization or monitoring during this time as the conversation will be private between the two user types. Any response from the buyer will come directly to the sellers portal.

**User Story 9:**

Admin Block User:
Admin will have logged in, exited their home page, and be on the page where they can see all active user pages where they can click on a specific user. If the user is not blocked during the process of creating their account, admin has the option to block a user of any type at any time. Under the selected user, admin can monitor all activity and will be able to choose further actions of blocking or contacting. Choosing to block user will redirect admin to a page where they briefly describe why the user is being blocked and submit the form. This request to block must be verified by another admin user before the user is removed from the database.

**User Story 10:**

Buyer View Cart:
A logged in buyer can view an empty cart, which will display "Your cart is empty" or the buyer would have already added items to their cart before choosing to interact with it. The buyer will choose the cart icon to be able to view their cart and upon that choice everything within their cart, if any, will be displayed. The book title and author will be displayed and underneath as a subtitle will be the specific seller to grant the buyer a brief overview of the specific book. Beside each item buyers will have the option to remove an item from the cart, and at the bottom of the cart the buyer will see their cart total cost and the option to check out. Any interactions with the cart will redirect the user.

**User Story 11:**

User Logout:
Regardless of the user, a user will have to be logged in to log out. No matter what page of the website the user is on they have the option to see the log out icon at the top of the page and be redirected to the website launch page where they choose to sign in/ register. If the user closes the website without properly logging out, they will automatically be logged out in a force quit.

**User Story 12:**

User View Account Information:
User, be it admin, buyer, or seller, will already have signed in to be able to see the homepage. From the homepage's main menu, the user will be able to access their account information. By choosing to view account information, the user specific information will be pulled from the database to be displayed. For their account information, the user will be able to request to change their information which will be processed and updated in the database.

**User Story 13:**

Buyer Checkout:
Buyer will have to already have to be viewing cart to be able to buy their cart. The buyer will be able to click a checkout button found at the bottom of the cart next to their total cost. They will be redirected to a page that repeats the total costs of their cart and required to enter their payment information, shipping address, and billing address, or verify saved information, before being asked to buy cart again. The user will then check out the items and the availability of items will be adjusted in the inventory database. They will be redirected to the homepage and purchase request email will be sent to the buyer.

**User Story 14:**

Buyer Compare Item:
Buyer would have already logged in, searched, and loaded the book selection page. On this page buyers will be able to compare prices from different sellers and book quality (new, used, or worn/old) for the same book. They will be granted a preview of prices and quality under each book before making a direct selection.

**User Story 15:**

Admin Monitor Use:
Admin will have logged in, exited their main menu ad be under "Active User Accounts," where they can click on a specific user. Under the selected user, admin can monitor all account activity, such as log in and log out activity and purchases, and will be able to choose further actions of blocking or contacting.

