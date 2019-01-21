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
 `JSON body: {title: , price: , inventory_count:}

Return JSON object of product with product_id 4
