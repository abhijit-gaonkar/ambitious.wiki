For logical separation of DataStore, **Private-tables-per-service** approach is used where each service owns a set of tables that must only be accessed by that service.<br>

#### Table: user
Grant table level permissions to user ‘auth' which will be used by Auth cart micro service

![](https://github.com/abhijit-gaonkar/ambitious/blob/master/img/user_table.png)


#### Table: product
Grant table level permissions to user ‘product' which will be used by Product cart micro service

![](https://github.com/abhijit-gaonkar/ambitious/blob/master/img/product_table.png)

#### Table: shopping_cart
Grant table level permissions to user ‘shopping_cart' which will be used by Shopping cart micro service

![](https://github.com/abhijit-gaonkar/ambitious/blob/master/img/shopping_cart_table.png)

#### Table: order
Grant table level permissions to user ‘order' which will be used by Order micro service

![](https://github.com/abhijit-gaonkar/ambitious/blob/master/img/order_table.png)

#### Table: fulfillment
Grant table level permissions to user ‘fulfillment' which will be used by Fulfillment micro service

![](https://github.com/abhijit-gaonkar/ambitious/blob/master/img/fulfillment.png)
