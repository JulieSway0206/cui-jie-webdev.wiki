I am going to build an online bookstore application called Delightreads. And the APIs i will use are from Google Books APIs.
# Introduction to Google Books APIs
Google Books APIs offer two individual APIs, and i am gonna use the first one:
1. Books API v1: Google books has a mission to digitize the world's book content and make it more discoverable on the Web. The Books API is a way to search and access that content.
2. Fulfillment Inventory API: The Fulfillment Inventory API can help you stay up-to-date on the availability of your inventory in Amazon's fulfillment network.
4. Embedded Viewer API: The Embedded API lets you embed book content from Google Books directly in your web pages with JavaScript.
# Description of Project
The online bookstore application i am going to work on is a book selling platform for people. Both sellers and buyers use this platform to trade with each other. So the online store application will present several basic functions. For buyers, you can search for books, view book details, but you need to sign in if you wanna send buying request to seller. For sellers, they need to create an account and then they can use the services built for sellers, such as making description and price for their books, uploading inventory, accept order, staying up-to-date on the availability of seller's inventory, retrieving order information.
# Domain Objects
1. Products(Books)
2. Oders
3. Inventory
## Relation with other objects
1. Each book has zero to many orders, one inventory.
2. Each order has one book.
3. Each Inventory has one book.

# Human Users
1. seller
2. buyer
3. admin
4. anonymous user
## Goals the users can accomplish
1. A seller can search for books on my website, create and make description and price for their books on my application, upload inventory and manage orders, stay up-to-date on the availability of seller's inventory, retrieve order information.
2. A buyer can search for books on my website, send buying request to the seller, view their orders, following sellers.
3. A admin can CRUD (Create/Read/Update/Delete) sellers and buyers, CRUD online orders, CRUD following relationship, CRUD books.
4. An anonymous users can search for books, view book details.
## Relations with other users
1. A buyer can send buying message to seller and follow sellers he likes.
2. A seller can read the buying message from buyer.
## Relations with domain objects
1. A seller can search books, upload inventory, retrieve orders, and sell books.
2. A buyer can search, buy a book, view and manage his orders.