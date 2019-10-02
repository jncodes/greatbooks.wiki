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