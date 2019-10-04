## users

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | null false, primary key   |
| username        | string    | null false, index, unique |
| password_digest | string    | null false                |
| session_token   | string    | null false, index, unique |
| created_at      | datetime  | null false                |
| updated_at      | datetime  | null false                |

## shelves

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | null false, primary key   |
| name        | string    | null false                |
| exclusive   | boolean   | default false, null false |
| user_id     | integer   | null false, index         |
| created_at  | datetime  | null false                |
| updated_at  | datetime  | null false                |
* model-level constraint on exclusive true shelves

## shelvedbooks

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | null false, primary key   |
| name        | string    | null false                |
| user_id     | integer   | null false, index         |
| book_id     | string    | null false, index         |
| created_at  | datetime  | null false                |
| updated_at  | datetime  | null false                |
* model-level validation for uniqueness of (shelf_id, book_id)

## reviews

| columnn name | data type | details                 |
|--------------|-----------|-------------------------|
| id           | integer   | null false, primary key |
| rating       | integer   | null false              |
| review       | text      |                         |
| user_id      | integer   | null false, index       |
| book_id      | string    | null false, index       |
| created_at   | datetime  | null false              |
| updated_at   | datetime  | null false              |
* model-level validation for uniqueness of (review_id, user_id, book_id)