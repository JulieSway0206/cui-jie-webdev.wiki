I am going to build an online bookstore application called Delightreads. And the APIs i will use are from Google Books APIs.
# Introduction to Google Books APIs
Google Books APIs offer two individual APIs, and i am gonna use the first one:
1. Books API v1: Google books has a mission to digitize the world's book content and make it more discoverable on the Web. The Books API is a way to search and access that content.
2. Fulfillment Inventory API: The Fulfillment Inventory API can help you stay up-to-date on the availability of your inventory in Amazon's fulfillment network.
4. Embedded Viewer API: The Embedded API lets you embed book content from Google Books directly in your web pages with JavaScript.
# Description of Project
The online bookstore application i am going to work on is a book selling platform for people. Both sellers and buyers use this platform to trade with each other. So the online store application will present several basic functions. For buyers, you can search for books, view book details, read reviews, but you need to sign in if you wanna add a book to shopping cart, checkout, cancel an order, review books. For sellers, they need to create an account and then they can use the services built for sellers, such as making description and price for their books, uploading inventory, accept order, staying up-to-date on the availability of seller's inventory, retrieving order information, replying the reviews of customers.
# Domain Objects
1. Products(Books)
2. Oders
3. Inventory
4. Review
## Relation with other objects
1. Each product has zero to many orders, zero to many reviews, one inventory.
2. Each order has one to many products.
3. Each Inventory has one product.
4. Each review is about one product.
# Human Users
1. seller
2. buyer
3. admin
4. anonymous user
## Goals the users can accomplish
1. A seller can create and make description and price for their products on my application, upload inventory and order data to Amazon, stay up-to-date on the availability of seller's inventory, retrieve order information, reply the reviews of customers.
2. A buyer can search for products on Amazon, add to a shopping list, checkout, view their orders, cancel an order, review products.
3. A admin can CRUD (Create/Read/Update/Delete) sellers and buyers, CRUD online orders, favorite products.
4. An anonymous users can search for products, view product details, read product reviews.
## Relations with other users
1. A buyer can read and comment reviews of other buyers for a product.
2. A seller can read and reply reviews of buyers for their product.
## Relations with domain objects
1. A seller can upload inventory, retrieve orders, and sell products, reply reviews.
2. A buyer can search, buy and review a product, view and cancel his orders.