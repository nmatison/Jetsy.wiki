## HTML
* `GET / StaticPagesController #root`
## API EndPoints
### `users`
* `GET /api/users` -seller search page
* `GET /api/users/:id` -user/seller show page
* `POST /api/users` - sign up

### `session`
* `POST /api/session` -log in
* `DELETE /api/session` - log out

### `products`
* `GET /api/products` - returns all products(filtered out by params in the search)
* `GET * `POST /api/products - create a new product
* `PATCH /api/products - update a product`
* `DELETE /api/products - delete a product`
/api/products/:id - product show page

###Shopping Cart
* `GET /api/shopping_cart`-use count of all products to display the #of products on the main page (or when cart is clicked).
*`GET /api/shopping_cart/:id`-displays the shopping cart all products contained.
*`POST /api/shopping_cart`-create shopping cart
*`PATCH /api/shoppping_cart`-update shopping cart

###Reviews/Ratings
* `POST /api/products/reviews`-displays review/rating
* `DELETE /api/reviews`-delete a review

## Bonus (if time permits)
###`Favorites`
*


### `Reviews/Ratings
