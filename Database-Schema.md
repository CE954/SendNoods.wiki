# Postgres Database Schema

## `users`
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | bigint    | not null, primary key     |
| name            | string    | not null                  |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | timestamp | not null                  |
| updated_at      | timestamp | not null                  |
- index on `email, unique: true`
- index on `session_token, unique: true`
- `has_one session`
- `has_many reviews`
- `has_one cart`

## `products`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | bigint    | not null, primary key |
| name        | string    | not null              |
| desc        | text      | not null              |
| price       | decimal   | not null              |
| created_at  | timestamp | not null              |
| updated_at  | timestamp | not null              |
- `has_many cart_items`
- `has_many reviews`

## `reviews`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | bigint    | not null, primary key          |
| user_id     | bigint    | not null, foreign key, indexed |
| product_id  | bigint    | not null, foreign key, indexed |
| body        | text      | not null                       |
| rating      | integer   | not null                       |
| created_at  | timestamp | not null                       |
| updated_at  | timestamp | not null                       |
- foreign key `user_id`
- foreign key `product_id`
- `belongs_to user`
- `belongs_to product`

## `carts`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| id           | bigint    | not null, primary key          |
| user_id      | bigint    | not null, foreign key, indexed |
| cart_item_id | bigint    | not null, foreign key, indexed |
| total        | decimal   | not null, default `0.00`       |
| created_at   | timestamp | not null                       |
| updated_at   | timestamp | not null                       |
- foreign key `user_id`
- foreign key `cart_item_id`
- `belongs_to user`
- `has_many cart_items`

## `cart_items`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | bigint    | not null, primary key          |
| product_id  | bigint    | not null, foreign key, indexed |
| cart_id     | bigint    | not null, foreign key, indexed |
| quantity    | integer   | not null                       |
| created_at  | timestamp | not null                       |
| updated_at  | timestamp | not null                       |
- foreign key `product_id`
- foreign key `cart_item_id`
- `belongs_to cart`
- `belongs_to product`