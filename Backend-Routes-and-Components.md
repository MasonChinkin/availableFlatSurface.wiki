## Frontend Routes

### Components
* Root
  * App
    * Nav Bar
    * (Other Components)
    * Footer

### Routes
The following routes, defined in App, will render components between `NavBar` and `Footer`.

* `/`
  * `ResSearchForm`
  * `SuggestedRestaurants`
    * `RestaurantSquare`
  * `SuggestAddRestaurant`

* `/signup`
  * `SessionForm`

* `/signin`
  * `SessionForm`

* `/search`
  * `CompactResSearchForm`
  * `FilterSideBar`
  * `SearchResults`
    * `SearchResultItem`
  * `NewsletterSignUp`

* `/user/:id`, defaults to `/user/:id/reservations`
  * `ProfilePageTabs`
  * `ProfilePagePoints`
  * `/user/:id/reservations`
    * `ReservationList`
      * `ReservationListItem`
  * `/user/:id/saved-restaurants`
    * `ReservationList`
      * `ReservationListItem`
  * `/user/:id/account-details`
    * `SessionForm`, edit version