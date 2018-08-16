
### `Users`
|Column|Data-Type|Details|
|------|---------|-------|
| `id`  | integer  | not null, primary_key, unique  |
| `username`  | string  |not null, unique, indexed   |
| `password_digest`  | string  |not null|
| `session_token`  | string  | not null, unique, indexed  |
| `date_created`  | integer  | not null |

* A user has many products, reviews, and a shopping cart.
* `Username` and `session_token` are indexed

### `Products`
|Column|Data-Type|Details|
|------|---------|-------|
| `id`  | integer  | not null, primary_key, unique  |
| `user_id`  | integer  |not null, indexed, foreign key   |
| `product_name`  | string  |not null, indexed|
| `description`  | text  | not null |
| `price` | float | not null|
| `date_created`  | integer  | not null |

* A product belongs to a user and it has many reviews.
* `User_id` and `product_name` are indexed.

### `Shopping Cart`
|Column|Data-Type|Details|
|------|---------|-------|
| `id` | integer  | not null, primary_key, unique  |
| `user_id`  | integer  |not null, indexed, foreign key   |

* A shopping cart belongs to a user, and it has many products.
* `user_id` is indexed.

### `Shopping Cart Item`
|Column|Data-Type|Details|
|------|---------|-------|
| `id` | integer  | not null, primary_key, unique  |
| `shopping_cart_id`  | integer  |not null, indexed, foreign key|
| `product_id`  | integer  |not null, indexed, foreign key|
| `quantity` | integer | not null|
| `date_created`  | integer  | not null |

* checkout belongs to a shopping cart and a product.
* `shopping_cart_id` and `product_id` are both indexed.

### `Reviews/Ratings`
|Column|Data-Type|Details|
|------|---------|-------|
| `id`  | integer  | not null primary_key, unique  |
| `user_id`  | integer  |not null, indexed, foreign key   |
| `product_id`  | integer  |not null, indexed, foreign key|
| `rating` | integer | not_null |
| `title` | string | |
| `body`  | text  |  |
| `date_created`  | integer  | not null |

* Reviews belong to a user and a product.
* `user_id` and `product_id` are indexed

## Bonus (if time permits)

### `Favorites`
|Column|Data-Type|Details|
|------|---------|-------|
| id  | integer  | not null primary_key, unique  |
| user_id  | integer  |not null, indexed, foreign key   |
| product_id  | integer  |not null, indexed, foreign key|
| date_created  | integer  | not null |

### `Categories`
|Column|Data-Type|Details|
|------|---------|-------|
| id  | integer  | not null primary_key, unique  |
|category_name| string| not null, unique, indexed|
| date_created  | integer  | not null |

### `Categorizes (joins table for categories and products)`
|Column|Data-Type|Details|
|------|---------|-------|
| id  | integer  | not null primary_key, unique  |
|product_id| string| not null, unique, indexed|
| category_id  | integer  | not null |
| date_created  | integer  | not null |