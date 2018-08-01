|Column|Data-Type|Details|
|------|---------|-------|
| id  | integer  | not_null, primary_key, unique  |
| username  | string  |not_null, unique, indexed   |
| password_digest  | string  |not_null   |
| session_token  | string  | not_null, unique, indexed  |
| created_at  | integer  | not_null |
|   |   |   |