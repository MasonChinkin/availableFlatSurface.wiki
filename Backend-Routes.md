## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### Users
* `POST /api/users` - sign up
* `PATCH /api/users/:id` - returns user info for profile account details

### Reservations
* `POST /api/users/:id/reservations` - add reservations
* `PATCH /api/users/:id/reservations/:res_id` - edit reservation
* `PATCH /api/users/:id/reservations/:res_id` - cancel reservation (does not delete it)

### Saved Restaurants
* `GET /api/users/:id/saved-restaurants` - see all saved restaurants
* `POST /api/users/:id/saved-restaurants` - add restaurant to saved restaurants
* `DELETE /api/users/:id/reservations/:res_id` - removed restaurant to saved restaurants

### Session
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### Restaruants
* `GET /api/restaurants` - returns restaurants for restaurant search with average review rating
* `GET /api/restaurants/:id` - returns restaurant details and reviews
* `POST /api/restaurants` - Create restaurant
* `PATCH /api/restaurant/:id` - Edit restaurant

### Reviews
* `POST /api/reviews` - Add review
* `PATCH /api/reviews/:id` - Edit review