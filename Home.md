Welcome to the HipCamp wiki!

`user`
| `column name`     | `data type` | `details`                 |
|-------------------|-------------|---------------------------|
| `id`              | integer     | not null, primary ley     |
| `username`        | string      | not null, indexed, unique |
| `first_name`      | string      | not null                  |
| `last_name`       | string      | not null                  |
| `email`           | string      | not null, indexed,unique  |
| `password_digest` | string      | not null                  |
| `session_token`   | string      | not null, indexed, unique |
| `created_at`      | datetime    | not null                  |
| `updated_at`      | datetime    | not null                  |