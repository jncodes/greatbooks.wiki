## users

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | null false, primary key   |
| name            | string    | null false                |
| email           | string    | null false, index, unique |
| password_digest | string    | null false                |
| session_token   | string    | null false, index, unique |
| created_at      | datetime  | null false                |
| updated_at      | datetime  | null false                |

## shelves

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | null false, primary key   |
| name        | string    | null false                |
| exclusive   | boolean   | null false                |
| user_id     | integer   | null false, index         |
| created_at  | datetime  | null false                |
| updated_at  | datetime  | null false                |

## shelvedbooks

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | null false, primary key   |
| name        | string    | null false                |
| exclusive   | boolean   | null false                |
| user_id     | string    | null false, index, unique |
| created_at  | datetime  | null false                |
| updated_at  | datetime  | null false                |

## reviews

| columnn name | data type | details                 |
|--------------|-----------|-------------------------|
| id           | integer   | null false, primary key |
| rating       | integer   | null false              |
| review       | text      |                         |
| user_id      | integer   | null false, index       |
| book_id      | integer   | null false, index       |
| created_at   | datetime  | null false              |
| updated_at   | datetime  | null false              |