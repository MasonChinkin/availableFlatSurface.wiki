This clone of openTable will allow users to create, search for, view, and make reservations at restaurants.

## Primary MPVs

### 1. User Auth
* User can sign up, sign in, and log out
* Auth and Protected react-routes enforce what components are visible based on logged_in boolean

### 2. Hosted on Heroku
### 3. Production quality README
### 4. Create and search for restaurants
* Use partial to keep Create and Edit form code DRY
* Restaurants have an admin user who can see an edit button on the restaurant show page
* Google Maps integration

### 5. Reservations
* Current and past reservations will be stored in the same database
* Canceled reservations persist with a canceled boolean set to true

### 6. Ratings/reviews
* One review per restaurant for each user, then they see an edit/delete review option.

### 7. Saved Restaurants

## Bonus Goals

* Menu on the restaurant show page
* Discover/Explore
* Points for bookings and usage of site