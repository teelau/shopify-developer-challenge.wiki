# Query products
### Endpoint
`/products`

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

Return JSON object of product with product_id 4

# Create Shopping Cart
`/shopping_carts`

### Method Header
`POST`

### Example:
 `POST /shopping_carts`

