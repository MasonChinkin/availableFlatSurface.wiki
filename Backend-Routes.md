## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### Users
* `POST /api/users` - sign up
* `GET /api/users` - profile details, will include saved restaurants, points, reservations, etc.
* `PATCH /api/users/:id` - returns user info for profile account details

### Reservations
* `POST /api/users/:id/reservations` - add reservations
* `PATCH /api/reservations/:res_id` - edit or cancel reservation, canceling does not delete row

### Saved Restaurants
* `POST /api/users/:id/saved-restaurants` - add restaurant to saved restaurants
* `DELETE /api/users/:id/reservations/:res_id` - removed restaurant to saved restaurants

### Session
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### Restaruants
* `GET /api/restaurants` - returns restaurants for restaurant search with average review rating
* `GET /api/restaurants/:id` - returns restaurant details and reviews
(BONUS)
* `POST /api/restaurants` - Create restaurant
* `PATCH /api/restaurants/:id` - Edit restaurant