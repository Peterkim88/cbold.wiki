# Backend Routes

## HTML

+ `GET /` - `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `items`
+ `GET /api/items` - returns products in cart
+ `GET /api/items/:product_id` - returns product
+ `POST /api/items/new` - creates a product in cart
+ `PATCH /api/items/:item_id` - edit a product in cart
+ `DELETE /api/items/:item_id` - remove a product in cart

### `cart_items`
+ `GET /api/cart_items` - returns products in cart
+ `GET /api/cart_items/:product_id` - returns product
+ `POST /api/cart_items/new` - creates a product in cart
+ `PATCH /api/cart_items/:item_id` - edit a product in cart
+ `DELETE /api/cart_items/:item_id` - remove a product in cart

### `reviews`
+ `POST /api/reviews` - leave review of a product
+ `DELETE /api/reviews/:id` - delete review of a product