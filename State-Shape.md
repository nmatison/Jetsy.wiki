```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "Nick92",
        passwordDigest: "hashed1234",
        sessionToken: "urlsafe1234",
        imageUrl: "need_to_figure_this_out.jpg"
      },
      2: {
        id: 2,
        username: "Jeffeasy",
        passwordDigest: "hashed1234",
        sessionToken: "urlsafe1234",
        imageUrl: "need_to_figure_this_out.jpg"
      },
      3: {
        id: 3,
        username: "momof4",
        passwordDigest: "hashed1234",
        sessionToken: "urlsafe1234",
        imageUrl: "need_to_figure_this_out.jpg"
      }
    },
    products: {
      1: {
        id: 1,
        userId: 2,
        productName: "travel pillow",
        description: "A nice and comfy travel-sized pillow.",
        price: "$41.12",
        imageUrl:"still_need_to_figure_this_out.jpg"
      },
      2: {
        id: 2,
        userId: 1,
        productName: "256 Travel Tips",
        description: "256 Fun Travel Trips!",
        price: "$25.79",
        imageUrl: "still_need_to_figure_this_out.jpg"
      }
    },
     shoppingCart: {
      1: {
        id: 1,
        userId: 3,
        productId: 2,
        quantity: 9
      },
      23: {
        id: 23,
        userId: 1,
        productId: 1,
        quantity: 1
      }
    },
    reviews: {
      1: {
        id: 1,
        userId: 2,
        productId: 2,
        rating: 4,
        body: "Great but not perfect"
      },
      2: {
        id: 2,
        userId: 1,
        productId: 1,
        rating: 5,
        body: "5 big ones"
      }
    },
    favorites: {
      1: {
        id: 1,
        userId: 2,
        productId: 2
      }
    },
    categories: {
      1: {
        id: 1,
        categoryName: "Books",
      },
      2: {
        id: 2,
        categoryName: "Comfort"
      },
    },
    categorizes: {
      1. {
        productId: 1,
        categoryId: 2
      },
      2. {
        productId: 2,
        categoryId: 1
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    NewUser: ["Username and/password cannot be blank"],
    ReviewForm: ["Rating cannot be blank"]
  },
  session: { currentUserId: 1 }
}
```