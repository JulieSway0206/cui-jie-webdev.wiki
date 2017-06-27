This page will guide you on how to test the user to user and domain object relations.
# User to User relations(Following)
dan is a buyer in my website and he can click the Books tab in the navbar and search for books in this website. After clicking check this book button of a particular book he may be interested in, he can see the detailed information of this book, both from the seller and google books information. books he is interested in, in the book detail page, she can check the seller's information.
![](https://github.com/JulieSway0206/cui-jie-webdev/blob/master/image/seller.png)
After clicking the username of the seller, which is alice here, he can see all the books this user sells on this website as a seller. And if dan is interested in the books of this seller and wanna follow alice, he can click the green follow button to follow alice.
![](https://github.com/JulieSway0206/cui-jie-webdev/blob/master/image/follow.png)
If dan wanna see all the sellers he follows, he can go to the profile page, and click the green following button on the left side to check those followed sellers.
![](https://github.com/JulieSway0206/cui-jie-webdev/blob/master/image/buyerfollow.png)
If dan doesn't want to follow a seller, he can click the remove button of that seller, or click the check button and enter to the seller's books page to click the unfollow button.
![](https://github.com/JulieSway0206/cui-jie-webdev/blob/master/image/sellerbooks.png)
# User to Domain relations(Buying and Adding Book)
## Seller Adding Book
After login in as alice(a seller), the landing page is her profile page, and if she clicks the green books button on the left side, she can navigate to the books page of her selling books.
![](https://github.com/JulieSway0206/cui-jie-webdev/blob/master/image/sellerprofile.png)
![](https://github.com/JulieSway0206/cui-jie-webdev/blob/master/image/addbook.png)
After clicking add book button, she enters to the update book page, there she can also delete a book.
![](https://github.com/JulieSway0206/cui-jie-webdev/blob/master/image/bookupdate.png)
After she adds a new book, anonymous user, seller user, buyer user can see the new book in the selling books page after clicking the Books button in the nav bar, and admin, can manipulate this book in admin book page.
![](https://github.com/JulieSway0206/cui-jie-webdev/blob/master/image/mainbookspage.png)
## Buyer Buying Book
After logged in as dan, he lands in his profile page, and then clicks the Books tab in the nav bar, which navigates him to the books selling page, there he can search books in several ways(Name, Author, ISBN) shown below.
![](https://github.com/JulieSway0206/cui-jie-webdev/blob/master/image/searchbook.png)
After clicking the check this book button he enters to the book details page, which introduces buyers book information both from google books provided by GOOGLE BOOKS API and the seller.
![](https://github.com/JulieSway0206/cui-jie-webdev/blob/master/image/bothinfobook.png)
In the top of this page, the buyer can fill out the request form and send the buying request to this book's seller.
![](https://github.com/JulieSway0206/cui-jie-webdev/blob/master/image/sendbuy.png)
Now let us go to dan's orders page by clicking the green orders button on the left side of his profile page.
![](https://github.com/JulieSway0206/cui-jie-webdev/blob/master/image/profile.png)
Now you can see all the orders of him with different status.
![](https://github.com/JulieSway0206/cui-jie-webdev/blob/master/image/buyerorder.png)