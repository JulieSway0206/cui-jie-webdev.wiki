# Class Diagram
![](https://github.com/JulieSway0206/cui-jie-webdev/blob/master/web-project%20-%20Page%201.png)
# Description of Design
1.Special users (administrator and anonymous users) are not included in the class diagram. Administrator can CRUD(Create/Read/Update/Delete) all the instances of the classes in the diagram. Anonymous users can only search for products, view product details and read product reviews.
2.Users: Customer has five attributes(customerId, username, password, address, phone) and seven method(searchProduct(), addToShoppingCart(), checkout(), cancelOrder