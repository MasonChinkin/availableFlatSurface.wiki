`Users`

| column_name     | data_type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary_key     |
| name            | string    | not null, indexed         |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| vip             | boolean   | not null                  |

`Restaurants`

| column_name     | data_type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, indexed     |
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

`user_restaurant_reviews`

| column_name     | datatype | details               |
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

`user_reservations`


`user_saved_restaurants`


`restaurant_cuisines`


`restaurant_additional_tags`


`restaurant_menu`
