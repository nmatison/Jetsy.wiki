```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "Nick92",
        password_digest: "hashed1234",
        session_token: "urlsafe1234",
        image_url:"need_to_figure_this_out.jpg"
      },
      2: {
        id: 2,
        username: "Jeffeasy",
        password_digest: "hashed1234",
        session_token: "urlsafe1234",
        image_url:"need_to_figure_this_out.jpg"
      },
      3: {
        id: 3,
        username: "momof4",
        password_digest: "hashed1234",
        session_token: "urlsafe1234",
        image_url:"need_to_figure_this_out.jpg"
      }
    },
    products: {
      1: {
        id: 1,
        user_id: 2,
        product_name: "travel pillow",
        description: "A nice and comfy travel-sized pillow.",
        price: "$41.12",
        image_url:"still_need_to_figure_this_out.jpg"
      },
      2: {
        id: 2,
        user_id: 1,
        product_name: "256 Travel Tips",
        description: "256 Fun Travel Trips!",
        price: "$25.79",
        image_url:"still_need_to_figure_this_out.jpg"
      }
    },
     shoppingCart: {
      1: {
        id: 1,
        user_id: 3,
        product_id: 2,
        quantity: 9
      },
      23: {
        id: 23,
        user_id: 1,
        product_id: 1,
        quantity: 1
      }
    },
    reviews: {
      1: {
        id: 1,
        user_id: 2,
        product_id: 2,
        rating: 4,
        body: "Great but not perfect"
      },
      2: {
        id: 2,
        user_id: 1,
        product_id: 1,
        rating: 5,
        body: "5 big ones"
      }
    },
    favorites: {
      1: {
        id: 1,
        user_id: 2,
        product_id: 2
      }
    },
    categories: {
      1: {
        id: 1,
        category_name: "Books",
      },
      2: {
        id: 2,
        category_name: "Comfort"
      },
    },
    categorizes: {
      1. {
        product_id: 1,
        category_id: 2
      },
      2. {
        product_id: 2,
        category_id: 1
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    New User: ["Username and/password cannot be blank"],
    ReviewForm: ["Rating cannot be blank"],
  },
  session: { currentUserId: 1 }
}
```