```{
  entities: {
    users: {
      2: {
        id: 2,
        username: "awesomesauce",
        email: "awesomesauce@gmail.com",
        vip: false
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
    tags: {
      1: {
        id: 1,
        tag: "Italian",
        cuisine: true
      }
    },
    restaurantTags: {
      2: {
        id: 2,
        tag_id: 1,
        restaurant_id: 3
      }
    },
    reservations: {
      20: {
        id: 20,
        reservation: "Wed Feb 20 2018 22:26:23 GMT-0800",
        num_people: 4,
        restaurant_id: 1,
        user_id: 3
      }
    },
    userSavedRestaurants: {
      22: {
        id: 22,
        restaurant_id: 1,
        user_id: 3
      }
    },
    restaurantMenu: {
      25: {
        id: 25,
        mealtime: "Lunch",
        category: "Salads",
        title: "Cobb Salad",
        Price: 8.95,
        restaurant_id: 1
      }
    }
  },
  ui: {
    loading: true/false
    theme: dark/light (bonus)
    modal: null/deleteNote/encryptNote (bonus)
    fullscreen: true/false
    selectedNoteId: 5/null
  },
  errors: {
    login: ["Invalid credentials"]
  },
  session: {
    currentUserId: 5 
  }
}
```