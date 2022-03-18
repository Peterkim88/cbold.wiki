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

### `cart`
+ `GET /api/cart` - returns products in cart
+ `GET /api/cart/:product_id` - returns product
+ `POST /api/cart` - creates a product in cart
+ `PATCH /api/cart/:id` - edit a product in cart
+ `DELETE /api/cart/:id` - remove a product in cart

### `reviews`
+ `POST /api/reviews` - leave review of a product
+ `DELETE /api/reviews/:id` - delete review of a product