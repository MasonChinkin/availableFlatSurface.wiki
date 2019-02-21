`Users`

| column_name     | data_type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary_key     |
| name            | string    | not null, indexed         |
| email           | string    | not null                  |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| vip             | boolean   | not null                  |

`Restaurants`


`user_restaurant_reviews`


`user_reservations`


`user_saved_restaurants`


`restaurant_cuisines`


`restaurant_additional_tags`


`restaurant_menu`
