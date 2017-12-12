# Users
1. Anonymous user
2. admin
3. alice, a borrower
4. bob, a lender
# Test i: A user related to another user
## Test Example
A buyer follows a seller he is interested in:
1. Please check the Prototype wiki page, i wrote this very clearly with screenshots.
A buyer can send a buying request with a message sent out to the seller.
1. search for a book you like and click check this book to view details of this book, fill out the request form and click send buying request button, then the seller can see this message in this order by clicking the photo of the book cover.
##### Clicking the book cover in the order list of seller
![](https://github.com/JulieSway0206/cui-jie-webdev/blob/master/image/formessage.png)
##### Navigated to the buyer message page
![](https://github.com/JulieSway0206/cui-jie-webdev/blob/master/image/buyermessage.png)

# Test ii: A user searches for list of domain objects that match a criteria
## Test Example 
Anonymous user, buyer, seller can search for books by Name(title), Author, ISBN:
1. login in as dan as a buyer or alice as a seller or just be a anonymous user, click Books tab in the nav bar, and choose a searching way to search. I also gave out screenshot in Prototype wiki, please check.
# Test iii: 
## Test Example
A user views details of a particular book listed in the search results:
1. clicking on the green check this book button displays more details of this book, including the seller's information and the introduction from google books(using Google Books API). Checking Prototype wiki also helps.
# Test iv:
## Test Example
A user views all domain objects related to the user:
### Seller
1. After logged in as alice(a seller), the landing page is her profile page, you can see three green buttons on the left side of the profile page(profile, books, orders). Clicking on the green books button, alice can see all the books she adds that sells on this website. Please checking Prototype wiki again for this functionality.
2. Clicking the green orders button on the left of her profile page, she can list all the buying request from her buyers, and she can manipulate the order(accept, decline). For a new order, if she clicks "accept" on the right side of the order, the status of this order will be shipping for both the seller and the buyer. If she clicks "decline", which means rejecting this order, this order will be deleted from her list of orders, and from the buyer side, the status of this order will show as "rejected".PS: the seller can only accept an order if the inventory uploaded on the book edit page is not less than the quantity of the buyer's order(buying request).
![](https://github.com/JulieSway0206/cui-jie-webdev/blob/master/image/orderstatus.png)
### Buyer
1. After logged in as dan(a buyer), the landing page is his profile page, you can see three green buttons on the left side of the profile page(profile, following, orders). Clicking on the green following button, dan can see all the sellers he follows. Please checking Prototype wiki again for this functionality.
2. Clicking the green orders button on the left of his profile page, he can list all the orders. If the request is accepted by the seller, the status of the order will change from pending to shipping, otherwise, it will shows as "rejected", and the buyer can choose to delete the order. If the buyer clicked "received", the order will be deleted from the order list of buyer.
![](https://github.com/JulieSway0206/cui-jie-webdev/blob/master/image/buyerorderstatus.png)
# Test v: a user views all domain objects related to the user:
## Test Example
1. a buyer can see all the sellers he follows clicking the following button in the profile page. Please check the Prototype wiki with screenshot.
# Test vi: a user related to a domain object:
## Test Example
1. a buyer can buy a book
2. a seller can add a book
#### Please check Prototype wiki for more detailed steps with screenshots!!
# Test vii: a domain object related to another domain object:
## Test Example
1. an order only contains one book, i have introduced this for several times until now.
# Test viii: An admin CRUD
## Test Example
1. After logged in as admin, the first landing page is admin page, which you can choose what you wanna manage.
![](https://github.com/JulieSway0206/cui-jie-webdev/blob/master/image/admin.png)
2. Clicking Users, admin can manage all the users of this website.
3. An admin can fill the corresponding input field and clicks the plus button to create a user.
4. after admin navigates to the admin-user page, all the users will be listed there.
![](https://github.com/JulieSway0206/cui-jie-webdev/blob/master/image/adminuser.png)
5. clicking the edit pencil button of a user, this user's property will be shown in the input field, and then you can edit the user, after clicking ok button the user is updated.PS: if you edit a role, be sure to enter character like the placeholder.
![](https://github.com/JulieSway0206/cui-jie-webdev/blob/master/image/adminselected.png)
# If you have any other questions or suggestion about my project, please let me know, thanks!!