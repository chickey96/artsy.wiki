# Database Schema

## `users`

|column name |data type |details               |
|------------------|---------------|---------------------------|
| `id`              | integer       | not null, primary key     |
| `username`        | string        | not null, indexed, unique |
| `email`        | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |
+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`

## `products`

|column name |data type |details                    |
|-----------------|---------------|--------------------------------|
| `id`              | integer       | not null, primary key          |
| `title`           | string        | not null, indexed              |
| `artist_id`       | integer       | not null, indexed, foreign key |
| `price`           | float         | not null                       |
|`media_type`      | string        | not null, indexed              |
| `created_at`      | datetime      | not null                       |
| `updated_at`      | datetime      | not null                       |
+ `artist_id` references `users`
+ index on `artist_id`
+ index on `title`
+ index on `media_type`

## `comments`

|column name |data type |details                            |
|-----------------|---------------|----------------------------------------|
| `body`            | string        | not null,                              |
| `user_id`         | integer       | not null, indexed, foreign key         |
| `product_id`      | integer       | not null, indexed, foreign key         |
| `created_at`      | datetime      | not null                               |
| `updated_at`      | datetime      | not null                               |
+ `user_id` references `users`
+ `product_id` references `products`
+ index on `user_id`
+ index on `product_id`

## `cart`

|column name |data type |details                            |
|-----------------|---------------|----------------------------------------|
| `user_id`         | integer       | not null, indexed, foreign key, unique |
| `product_id`      | integer       | not null, indexed, foreign key         |
| `created_at`      | datetime      | not null                               |
| `updated_at`      | datetime      | not null                               |
+ `user_id` references `users`
+ `product_id` references `products`
+ index on `user_id`
+ index on `product_id`



