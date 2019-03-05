```
{
  entities: {
    users: {
      2: {
        id: 2,
        username: "awesomesauce",
        email: "awesomesauce@gmail.com",
        vip: false,
        reservations: [1,2,5,7],
        savedRestaurants: [3,5,6]
      }
    },
    restaurants: {
      20: {
        id: 20,
        name: "The Joint",
        streetAddress: "123 Awesome Lane",
        City: "San Francisco",
        State: "California",
        Country: "United States of America",
        dressCode: "formal",
        userId: 3,
      }
    },
    reservations: {
      20: {
        id: 20,
        reservation: "Wed Feb 20 2018 22:26:23 GMT-0800",
        numPeople: 4,
        restaurantId: 1,
        userId: 3
      }
    },
    userSavedRestaurants: {
      22: {
        id: 22,
        restaurantId: 1,
        userId: 3
      }
    },
  ui: {
    dropDown: true/false,
    SearchCalendar: true/false,
  },
  errors: {
    login: ["Invalid credentials"],
    formSubmit: ["Please complete required fields"]
  },
  session: {
    currentUserId: 5,
    name: Carol Danvers
  }
}
```