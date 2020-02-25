Welcome to the HipCamp wiki!

`Users`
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

`Trips`
| `column names` | `data type` | `details`        |
|----------------|-------------|------------------|
| `id`           | integer     | not null, unique |
| `user_id`      | integer     | not null         |
| `campsite_id`  | integer     | not null         |
| `start_date`   | datetime    | not null         |
| `end_date      | datetime    | not null         |
| `group_size`   | integer     | not null         |
| `created_at`   | datetime    | not null         |
| `updated_at`   | datetime    | not null         |

`Campsites`
| `column names` | `data type` | `details`        |
|----------------|-------------|------------------|
| `id`           | integer     | not null         |
| `capacity`     | integer     | not null         |
| `price`        | integer     | not null         |
| `venue`        | string      | not null, unique |
| `type`         | string      | not null         |
| `created_at`   | datetime    | not null         |
| `updated_at`   | datetime    | not null         |

`Reviews`
| `column names` | `data type` | `details`         |
|----------------|-------------|-------------------|
| `id`           | integer     | not null          |
| `title`        | string      | not null, indexed |
| `body`         | text        | not null          |
| `rating`       | integer     | not null          |
| `created_at`   | datetime    | not null          |
| `updated_at`   | datetime    | not null          |

`Campsites_reviews`
| `column names` | `data type` | `details` |
|----------------|-------------|-----------|
| `id`           | integer     | not null  |
| `review_id`    | integer     | not null  |
| `user_id`      | integer     | not null  |
| `campsite_id`  | integer     | not null  |

`Campsites_taggings`
| `column names` | `data type` | `details`             |
|----------------|-------------|-----------------------|
| `id`           | integer     | not null              |
| `campsite_id`  | integer     | not null, foreign key |
| `tag_id`       | integer     | not null, foreign key |
| `created_at`   | datetime    | not null              |
| `updated_at`   | datetime    | not null              |

`Tags`
| `column names` | `data type` | `details`             |
|----------------|-------------|-----------------------|
| `id`           | integer     | not null              |
| `campsite_id`  | integer     | not null, foreign key |
| `tag_id`       | integer     | not null, foreign key |
| `created_at`   | datetime    | not null              |
| `updated_at`   | datetime    | not null              |


