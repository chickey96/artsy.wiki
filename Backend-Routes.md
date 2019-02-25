HTML
* GET / StaticPagesController#root

API Endpoints

**users**
* POST /api/users - sign up
* GET /api/users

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

Note: comments does not include a GET route because we will have these routes render the product show api/products/show.json.jbuilder view

Note: shopping cart does not include a GET or PATCH route because we will have these routes render the api/products/index.json.jbuilder view and api/products/show.json.jbuilder view