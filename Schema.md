Postgres Database Schema 

## `users`

|   column name     |   data type   |   details                 |
|-------------------|---------------|---------------------------|
| `id`              | integer       | not null, primary key     |
| `first_name`      | string        | not null                  |
| `last_name`       | string        | not null                  |
| `username`        | string        | not null, indexed, unique |
| `email`           | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |

* index on `username`, unique: true 
* index on `email`, unique: true 
* index on `session_token`, unique: true
* has_many `reservations`, `reviews`, `favorites`

## `restaurants`
| **column_name**       | **data_type** | **details**               |
|-----------------------|---------------|---------------------------|
| `id`                  | integer       | not null, primary key     |
| `name`                | string        | not null, indexed         |
| `address`             | string        | not null, indexed, unique |
| `phone_number`        | integer       | not null, indexed, unique |
| `cuisine`             | string        | not null, indexed         |
| `details`             | string        | not null                  |
| `additional_features` | text          |                           |
| `hours`               | string        | not null                  |
| `dress_code`          | string        | not null                  |
| `website`             | string        | not null                  |
| `dining_style`        | text          | not null                  |
| `created_at`          | datetime      | not null                  |
| `updated_at`          | datetime      | not null                  |

* index on `name`
* index on `address`, `unique: true`
* index on `phone_number`, `unique: true`
* index on `cuisine`
* has_many `reservations`, `reviews`, `favorites`

## `reservations`

| **column_name**    | **data_type** | **details**                    |
|--------------------|---------------|--------------------------------|
| `id`               | integer       | not null, primary key          |
| `user_id`          | integer       | not null, indexed, foreign key |
| `restaurant_id`    | integer       | not null, indexed, foreign key |
| `first_name`       | string        | not null                       |
| `last_name`        | string        | not null                       |
| `phone_number`     | integer       | not null                       |
| `email`            | string        | not null                       |
| `date`             | date          | not null                       |
| `time`             | time          | not null                       |
| `party_size`       | integer       | not null                       |
| `special_requests` | text          |                                |
| `created_at`       | datetime      | not null                       |
| `updated_at`       | datetime      | not null                       |

* index on `user_id` 
* index on `restaurant_id` 
* belongs_to `user`
* belongs_to `restaurant`

## `reviews`

| **column_name**   | **data_type** | **details**                    |
|-------------------|---------------|--------------------------------|
| `id`              | integer       | not null, primary key          |
| `user_id`         | integer       | not null, indexed, foreign key |
| `restaurant_id`   | integer       | not null, indexed, foreign key |
| `overall_rating`  | integer       | not null, indexed              |
| `food_rating`     | integer       | not null                       |
| `ambiance_rating` | integer       | not null                       |
| `value_rating`    | integer       | not null                       |
| `noise_level`     | integer       | not null                       |
| `body`            | text          | not null                       |
| `created_at`      | datetime      | not null                       |
| `updated_at`      | datetime      | not null                       |

* index on `restaurant_id`
* index on `user_id`
* index on `overall_rating`
* belongs_to `user`, `restaurant`

## `favorites`

| **column_name** | **data_type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `user_id`       | integer       | not null, indexed, foreign key |
| `restaurant_id` | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* index on `user_id`
* index on `restaurant_id`
* belongs_to `user`, `restaurant`