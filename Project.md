I am going to build an online store application. And the APIs i will use are from Amazon Marketplace Web Service (Amazon MWS).
# Introduction to Amazon MWS API
Amazon MWS API offers several APIs, including the following:
1. Feeds API: The Amazon MWS Feeds API lets you upload inventory and order data to Amazon.
2. Fulfillment Inbound Shipment API: With the Fulfillment Inbound Shipment API, you can create and update inbound shipments of inventory in Amazon's fulfillment network.
3. Fulfillment Inventory API: The Fulfillment Inventory API can help you stay up-to-date on the availability of your inventory in Amazon's fulfillment network.
4. Orders API: With the Orders API, you can build simple applications that retrieve only the order information that you need.
# Domain Objects
1. Products
2. Oders
3. Shipment
4. Inventory
5. Category
# Relation with other objects
1. Each product has zero to one oder , shipment, and category.
2. Each oder has one to many products, one shipment.
3. Each shipment has one to many products.
4. Each Inventory has zero to  many products.
5. Each Category has many products.
# Human Users
1. seller
2. buyer
3. admin
4. anonymous user
# Goals the users can accomplish
