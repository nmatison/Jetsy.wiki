
### `Users`
|Column|Data-Type|Details|
|------|---------|-------|
| id  | integer  | not null, primary_key, unique  |
| username  | string  |not null, unique, indexed   |
| password_digest  | string  |not null|
|image_url| string | 
| session_token  | string  | not null, unique, indexed  |
| date_created  | integer  | not null |

### `Products`
|Column|Data-Type|Details|
|------|---------|-------|
| id  | integer  | not null, primary_key, unique  |
| user_id  | integer  |not null, indexed, foreign key   |
| product_name  | string  |not null|
| description  | text  | not null |
| price | float | not null|
|image_url|string|not null|
| date_created  | integer  | not null |

### `Shopping Cart`
|Column|Data-Type|Details|
|------|---------|-------|
| id  | integer  | not null, primary_key, unique  |
| user_id  | integer  |not null, indexed, foreign key   |
| product_id  | integer  |not null, indexed, foreign key|
| quantity | integer | not null|
| date_created  | integer  | not null |

### `Reviews/Ratings`
|Column|Data-Type|Details|
|------|---------|-------|
| id  | integer  | not null primary_key, unique  |
| user_id  | integer  |not null, indexed, foreign key   |
| product_id  | integer  |not null, indexed, foreign key|
| rating | integer | not_null |
| title | string | |
| body  | text  |  |
| date_created  | integer  | not null |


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