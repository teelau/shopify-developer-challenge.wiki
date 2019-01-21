# Query products
### Endpoint
`/products`

`/products?product_id=<int>`

`/products?available=<bool>`

Query the database for available products or products in stock

### Method Header
`GET`

### Example:

 `GET /products?product_id=4`

Return JSON object of product with product_id 4

 `GET /products`

Return a list of all products in the shop database

 `GET /products?available=true`

Return a list of all products in stock in the shop database

# Create products
### Endpoint
`/products`

Create products by inserting records into the database

### Method Header
`POST`

### Example:

 `POST /products`

 `JSON body: {title: <string>, price: <float>, inventory_count: <int>}`

Return `product_id` of new inserted product

# Create Shopping Cart
`/shopping_carts`

Create a new shopping cart and retrieve id of the newly created cart
### Method Header
`POST`

### Example:
 `POST /shopping_carts`

Return `shopping_cart_id` of new created shopping cart

# Add Products to an existing Shopping Cart
`/shopping_carts?cart=<int>&product=<int>`

Add products to the shopping cart based on `product_id` and specify the cart based on `cart_id`
### Method Header
`PUT`

### Example:
 `PUT /shopping_carts?cart=44&product=55`

Return status for successful or unsuccessful addition of a specified product with `product_id`: 55 to a specified cart with `cart_id`: 44

# Retrieve total cost of products in a shopping cart
`/shopping_carts/total?cart=<int>`

Return the sum of the total cost of all products currently in the specified shopping cart
### Method Header
`GET`

### Example:
 `GET /shopping_carts?cart=23`

Return the cost of all products currently in cart with `cart_id`: 23

# Purchase items in the cart
`/shopping_carts/purchase?cart=<int>`

Complete the purchase by decreasing all inventory of products in the cart by 1 and deleting the shopping cart
### Method Header
`PUT`

### Example:
 `PUT /shopping_carts/purchase?cart=43`

Deletes the shopping cart and decrements all inventory of products in the cart specified in `cart_id`: 43