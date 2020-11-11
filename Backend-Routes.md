# HTML
GET / StaticPagesController#root

# API Endpoints

## users
* GET /api/users - users profile
* POST /api/users - signup users

## session
* POST /api/session - signin
* DELETE /api/session - signout

## products
* GET /api/products - full list of products
* GET /api/products/:id - individual products
* POST /api/products/:id - create product (for sellers)
* PATCH /api/products/:id - update product (for seller)
* DELETE /api/products/:id - delete product (for seller)

## carts
* GET /api/cart/:id - individual users cart
* PATCH /api/cart/:id - update items in users cart
* DELETE /api/cart/:id - delete items in users cart

## comments/review
* GET /api/products/productId/review - return reviews on product page
* POST /api/products/review - post review on product page
* PATCH /api/products/productId/review - update reviews on product page owned by that users
* DELETE /api/products/productId/review - delete reviews on product page owned by that users





