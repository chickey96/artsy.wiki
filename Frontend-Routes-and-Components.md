**users**
* POST /api/users - sign up

**session**
* POST /api/session - log in
* DELETE /api/session - log out

**products**
* GET /api/products - returns relevant products (filtered by data/params)
* GET /api/products/:id - returns a product
* POST /api/products - create a product
* PATCH /api/products/:id - edit a product
* DELETE /api/products/:id - remove a product


**comments**
* POST /api/products/:product_id/comments - comment on a product
* DELETE /api/products/:product_id/comments - delete a comment
* PATCH /api/products/:product_id/comments/:id - edit a comment