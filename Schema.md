
# Users
|Column|Data-Type|Details|
|------|---------|-------|
| id  | integer  | not_null, primary_key, unique  |
| username  | string  |not_null, unique, indexed   |
| password_digest  | string  |not_null|
|image_url| string | 
| session_token  | string  | not_null, unique, indexed  |
| date_created  | integer  | not_null |
| date_updated  | integer  | not-null  |

# Products
|Column|Data-Type|Details|
|------|---------|-------|
| id  | integer  | not_null, primary_key, unique  |
| user_id  | integer  |not_null, indexed, foreign key   |
| product_name  | string  |not_null|
| description  | text  | not_null |
| price | float | |not_null|
| date_created  | integer  | not_null |
| date_updated  | integer  | not-null  |

# Shopping Cart
|Column|Data-Type|Details|
|------|---------|-------|
| id  | integer  | not_null, primary_key, unique  |
| user_id  | integer  |not_null, indexed, foreign key   |
| product_id  | integer  |not_null, indexed, foreign key|
| quantity | integer | |not_null|
| date_created  | integer  | not_null |
| date_updated  | integer  | not-null  |

# Reviews
|Column|Data-Type|Details|
|------|---------|-------|
| id  | integer  | not_null, primary_key, unique  |
| user_id  | integer  |not_null, indexed, foreign key   |
| product_id  | integer  |not_null, indexed, foreign key|
| rating | integer | not_null |
| body  | text  | not_null |
| date_created  | integer  | not_null |
| date_updated  | integer  | not-null  |
