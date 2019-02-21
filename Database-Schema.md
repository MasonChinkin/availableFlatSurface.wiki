## `users`

| column_name     | data_type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary_key     |
| name            | string    | not null, indexed         |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| vip             | boolean   | not null                  |

* `vip` users have a "vip" badge on their profile picture

## `restaurants`

| column_name     | data_type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary_key |
| name            | string    | not null              |
| description     | text      |                       |
| cost            | integer   |                       |
| street_address  | string    | not null              |
| city            | string    | not null              |
| state           | string    |                       |
| country         | string    | not null              |
| email           | string    |                       |
| phone           | string    |                       |
| website         | string    |                       |
| payment_options | string    |                       |
| dress_code      | string    |                       |
| neighborhood    | string    |                       |
| cross_street    | string    |                       |
| parking_details | string    |                       |
| user_id         | integer   | not null, foreign_key |

* `user_id` references creator/admin of restaurant page

## `tags`

| column_name   | data_type | details                      |
|---------------|-----------|------------------------------|
| id            | integer   | not null, primary_key        |
| tag           | string    | not null                     |
| cuisine       | boolean   | not null                     |

* `cuisine` boolean will be used to place tags in the appropriate section of restaurant show pages. Non-cuisine tags would include "wheelchair acceccible, family friendly, etc."

## `reservations`

| column_name   | data_type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary_key |
| reservation   | datetime  | not null              |
| num_people    | integer   | not null              |
| notes         | text      |                       |
| canceled      | boolean   |                       |
| canceled_at   | datetime  |                       |
| restaurant_id | integer   | not null, foreign_key |
| user_id       | integer   | not null, foreign_key |

* `restaurant_id` references `restaurants` table
* `user_id` references `users` table

## `user_restaurant_reviews`

| column_name     | data_type | details              |
|-----------------|----------|-----------------------|
| id              | integer  | not null, primary_key |
| overall_rating  | integer  | not null, out of 5    |
| food_rating     | integer  | not null, out of 5    |
| service_rating  | integer  | not null, out of 5    |
| anbience_rating | integer  | not null, out of 5    |
| body            | text     | not null              |
| helpful_count   | integer  | not null, increments  |
| restaurant_id   | integer  | not null, foreign_key |
| user_id         | integer  | not null, foreign_key |

* `restaurant_id` references `restaurants` table
* `user_id` references `users` table

## `reservations`

| column_name   | data_type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary_key |
| reservation   | datetime  | not null              |
| num_people    | integer   | not null              |
| notes         | text      |                       |
| canceled      | boolean   |                       |
| canceled_at   | datetime  |                       |
| restaurant_id | integer   | not null, foreign_key |
| user_id       | integer   | not null, foreign_key |

* `restaurant_id` references `restaurants` table
* `user_id` references `users` table

## `user_saved_restaurants`

| column_name   | data_type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary_key |
| restaurant_id | integer   | not null, foreign_key |
| user_id       | integer   | not null, foriegn_key |

* `restaurant_id` references `restaurants` table
* `user_id` references `users` table

## `restaurant_tags`

| column_name   | data_type | details                      |
|---------------|-----------|------------------------------|
| id            | integer   | not null, primary_key        |
| tag_id        | integer   | not null, foreign_key        |
| restaurant_id | integer   | not null, foreign_key        |

* `tag_id` references `tags` table
* `restaurant_id` references `restaurants` table

## `restaurant_menu`

| column_name   | data_type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary_key          |
| mealtime      | string    | not null, breakfast/etc        |
| category      | string    | not null, pizza/salad/etc      |
| title         | string    | not null, cheese/pepperoni/etc |
| price         | float     | not null                       |
| restaurant_id | integer   | not null, foreign_key          |

* `restaurant_id` references `restaurants` table