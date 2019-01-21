# /products
## Query and create products in the shop
### Method Header
`GET`

Example:

 `GET /products?product_id=4`

Return JSON object of product with product_id 4

 `GET /products`

Return a list of all products in the shop database

 `GET /products?available=true`

Return a list of all products in stock in the shop database

# /purchase
## 