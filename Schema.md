# Postgres Database Schema

## `USERS`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | bigint    | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ `has_many reviews`
+ `has_many reviews_businesses through reviews source:business` 
  
## `BUSINESSES TABLE`
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| `id`           | bigint    | not null, primary key |
| `name`         | string    | not null              |
| `city`         | string    | not null              |
| `state`        | string    | not null              |
| `zip_code`     | string    | not null              |
| `phone_number` | string    | not null              |
| `price_range`  | string    | not null              |
| `category`     | string    | not null              |
| `created_at`   | datetime  | not null              |
| `updated_at`   | datetime  | not null              |

+ `has_many reviews`
+ `has_many reviewers through reviews source: user`
  
## `REVIEWS TABLE`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | bigint    | not null, primary key          |
| `body`        | text      | not null                       |
| `rating`      | integer   | not null                       |
| `business_id` | integer   | not null, indexed, foreign key |
| `user_id`     | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

+ `business_id` references `business`  
+ `user_id` references `user`
+ index on `[business_id, user_id], unique: true`
+ `belongs_to user`
+ `belongs_to business`

// We don't need a separate index for `bussiness_id` or `user_id` because the first index adds it for us.