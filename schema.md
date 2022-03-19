# Postgres Database Schema

## `shopper`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ `has_many wishlist`

## `items`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `name`            | string    | not null                       |
| `description`     | text      | not null                       |
| `price`           | integer   | not null                       |
| `review_id`       | integer   | indexed, foreign key           |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `shopper_id` references `shopper`  
+ `item_id` references `items`
+ index on `[:item_id, :cart_id], unique: true`
+ `has_many categories`

## `category`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `name`            | string    | not null                       |
| `price`           | integer   | not null                       |
| `item_id`         | integer   | indexed, foreign key           |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `category_id` references `category`  
+ `item_id` references `items`
+ `belongs_to item`

## `cart_items`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `quantity`        | integer   | not null                       |
| `shopper_id`      | integer   | indexed, foreign key           |
| `item_id`         | integer   | indexed, foreign key           |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `category_id` references `category`  
+ `item_id` references `items`
+ `belongs_to item`

## `reviews`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `review`          | text      | not null                       |
| `rating`          | integer   | not null                       |
| `item_id`         | integer   | indexed, foreign key           |
| `author_id`       | integer   | indexed, foreign key           |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `reviews_id` references `review`  
+ `item_id` references `items`
+ `belongs_to item`
+ `belongs to user`