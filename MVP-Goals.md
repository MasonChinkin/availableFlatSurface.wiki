This clone of openTable will allow users to create, search for, view, and make reservations at restaurants.

## Primary MPVs

### 1. User Auth (Feb 27-28)
* User can sign up, sign in, view profile, edit account, and log out using Create, Read, Update, and Delete (CRUD).
* Auth and Protected react-routes enforce what components are visible based on logged_in boolean

### 2. Hosted on Heroku (Feb 28 - Mar1)

### 3. Search for restaurants (Mar 1 - 3)
* Use partial to keep Create and Edit form code DRY
* Restaurants have an admin user who can see an edit button on the restaurant show page
* Google Maps integration

### 4. Reservations (Mar 4 - 5)
* Profile page
* Current and past reservations will be stored in the same database
* Canceled reservations persist with a canceled boolean set to true

### 5. Ratings/reviews (Mar 5 - 6)
* One review per restaurant for each user, then they see an edit/delete review option.

### 6. Saved Restaurants (Mar 7)
* Saved restaurants render the heart button as full and will be listed in the saved tab of profile

### 7. Production README (Mar 7 - 8)

## Bonus Goals

* Menu on the restaurant show page (Mar 8)
* Discover/Explore
* Points for bookings and usage of the site