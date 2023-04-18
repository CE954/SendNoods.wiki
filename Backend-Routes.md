# API Endpoints

## users
- `GET /api/users/:id` - returns user information of cart and order history
- `POST /api/users` - signs up a new user

## session
- `POST /api/session` - login 
- `DELETE /api/session` - logout

## products
- `GET /api/products` - returns all products
- `GET /api/products/:id` - returns specific product

## reviews
- `GET /api/reviews` - returns all reviews of product
- `POST /api/reviews` - creates a review
- `PATCH /api/reviews/:id` - edits a review
- `DELETE /api/reviews/:id` - deletes a review

## cart_items
- `GET /api/cart_items` - returns all cart items
- `POST /api/cart_items` - adds an item to cart
- `DELETE /api/cart_items/:id` - removes an item from cart