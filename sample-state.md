Extensive product listing,
Search Bar,
Options for profile, cart, etc.

```js
{
  entities: {
    products: {
      1: {
        id: 1,
        name: "shampoo",
        description: "wash your hair",
        price: "$500.00"
      },
      2: {
        id: 2,
        name: "laptop",
        description: "buy before going to A/A",
        price: "$2500.00"
      },
      3: {
        id: 3,
        name: "socks",
        description: "feet smells",
        price: "$20.00"
      },
    },
    users: {
      12: {
        id: 11,
        username: "blue_congo",
        email: "blue_congo@amazon.com"
      },
      21: {
        id: 21,
        username: "red_basin",
        email: "red_basin@amazon.com"
      },
      33: {
        id: 33,
        username: "J_Wong",
        email: "j_wong@amazon.com"
      },
    },
    review: {
        1: {
           id: 1, 
           review: "never received it, some uber driver just dipped",
           rating: 1,
           item_id: 2,
           author_id: 33
        }
    }
  },
  ui: {
    loading: true/false,
  },
  errors: {
    login: ["Incorrect username/password combination"],
    reviewForm: ["review cannot be blank"],
  },
  session: { currentUserId: 12 }
}
```