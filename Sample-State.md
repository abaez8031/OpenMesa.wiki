```js
{
  entities: {
    users: {
      1: {
        id: 1,
        firstName: "Ariel",
        lastName: "Baez",
        phoneNumber: "7186227509",
        emailAddress: "example@example.com",
        address: "123 Main St"
      }
    },
    restaurants: {
      1: {
        id: 1,
        name: "KFC",
        phoneNumber: "3475006000",
        address: "456 South St",
        cuisine: Southern,
        description: "Finger lickin' good"        
      }
    },
    reservations: {
        1: {
           id: 1, 
           userId: 1,
           restaurantId: 1,
           time: "18:30"
        }
    },
    reviews: {
      1: {
         reviewerId: 1,
         restaurantId: 1,
         rating: 5,
         body: "That chicken was indeed finger lickin' good."
      }
    }
    
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    reviewForm: ["Review body cannot be blank"],
    reservations: ["Must select a time"]
  },
  session: { currentUserId: 1 }
}
```