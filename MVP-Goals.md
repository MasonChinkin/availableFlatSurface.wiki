This is a list of my primary "Minimal Viable Product" features and any bonus features I hope to include.

## Primary MPVs

1. User Auth
```
* User can sign up, sign in, and log out
* Auth and Protected react-routes enforce what components are visible based on logged_in boolean
```
2. Hosted on Heroku
3. Production quality README
3. Create and search restaurants
```
* Use partial to keep Create and Edit form code DRY
* Restaurants have an admin user who can see an edit button on the restaurant show page
```
4. Reservations
```
* Current and past reservations will be stored in the same database
* Canceled reservations persist with a canceled boolean set to true
```
5. Ratings/reviews
```
* One review per restaurant for each user, then they see an edit/delete review option.
```
6. Saved Restaurants