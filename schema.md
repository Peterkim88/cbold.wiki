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
  
## `wishlist`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `body`               | string    | not null                       |
| `shopper_id`         | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `shopper_id` references `shopper`
+ index on `shopper_id`
+ `belongs_to user`
  
## `cart`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `shopper_id`      | integer   | not null, indexed, foreign key |
| `item_id`         | integer   | not null, indexed, foreign key |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `shopper_id` references `shopper`  
+ `item_id` references `items`
+ index on `[:item_id, :shopper_id], unique: true`
+ `belongs_to item`
+ `belongs_to user`

## `items`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `cart_id`         | integer   | indexed, foreign key           |
<!-- | `vendor_id`       | integer   | not null, indexed, foreign key |              -->
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `shopper_id` references `shopper`  
+ `item_id` references `items`
+ index on `[:item_id, :cart_id], unique: true`
+ `belongs_to item`
<!-- + `belongs_to vendor` -->

// We don't need a separate index for `shopper_id` because the first index adds it for us.