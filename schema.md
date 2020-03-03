
# `users`
| column name       | data type   | details                   |
|-------------------|-------------|---------------------------|
| `id`              | integer     | not null, primary key     |
| `username`        | string      | not null, indexed, unique |
| `first_name`      | string      | not null                  |
| `last_name`       | string      | not null                  |
| `email`           | string      | not null, indexed,unique  |
| `password_digest` | string      | not null                  |
| `session_token`   | string      | not null, indexed, unique |
| `created_at`      | datetime    | not null                  |
| `updated_at`      | datetime    | not null                  |

* index on `username, unique: true` 
* index on `email, unique: true`
* index on `session_token, unique: true`
***
#  `bookings`
| column names  | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `user_id`     | integer   | not null, indexed, foreign key |
| `campsite_id` | integer   | not null, indexed, foreign key |
| `status`      | string    | not null                       |
| `start_date`  | datetime  | not null                       |
| `end_date`    | datetime  | not null                       |
| `group_size`  | integer   | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
* `status`: inclusion: {in: ["PENDING", "APPROVED", "DENIED"]}
* `user_id` references to the user who booked the trip
* `campsite_id` references to the campsite being booked
* index on `user_id`,`campsite_id`
***
# `owners`
| column names  | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, unique               |
| `user_id`     | integer   | not null, indexed, foreign key |
| `campsite_id` | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
* `user_id` references to the user who booked the trip
* `campsite_id` references to the campsite being booked
* index on `user_id`,`campsite_id`

# `campsites`
| `column names` | `data type` | `details`                      |
|----------------|-------------|--------------------------------|
| `id`           | integer     | not null, primary key          |
| `name`         | string      | not null, unique, indexed      |
| `capacity`     | integer     | not null                       |
| `price`        | integer     | not null                       |
| `venue_id`     | string      | not null, indexed, foreign key |
| `type`         | string      | not null                       |
| `lat`          | float       | not null                       |
| `lng`          | float       | not null                       |
| `created_at`   | datetime    | not null                       |
| `updated_at`   | datetime    | not null                       |

* `venue_id` references to the the city that the campsite is in.
* index on `venue_id`
* index on `name`, uniqueness: true'
* index on `[:lat, :lng], uniqueness: true`
* `type`: inclusion: {in: ["CAMPING", "RV", "GLAMPING"] }
***
# `venues`
| column names | data type | details           |
|--------------|-----------|-------------------|
| `id`         | integer   | not null, primary key          |
| `name`       | string    | not null, indexed, unique |
| `created_at` | datetime  | not null          |
| `updated_at` | datetime  | not null          |
* index on `name`

***
# `reviews`
| column names  | data type | details           |
|---------------|-----------|-------------------|
| `id`          | integer   | not null, primary key          |
| `title`       | string    | not null, indexed |
| `body`        | text      | not null          |
| `rating`      | integer   | not null          |
| `campsite_id` | integer   | not null, indexed, foreign key |
| `user_id`     | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null          |
| `updated_at`  | datetime  | not null          |

* rating, inclusion: (1..5)
* `review_id` references to the review made on the campsite 
* `user_id` references to the author of the review
* `campsite_id` references to the campsite being reviewed 
* indexed on `title`, `campsite_id`
* indexed on `[:user_id, :campsite_id], unique: true`

***

# `campsites_taggings`
| column name    | data type   | details               |
|----------------|-------------|-----------------------|
| `id`           | integer     | not null, primary key              |
| `campsite_id`  | integer     | not null, indexed, foreign key |
| `tag_id`       | integer     | not null, indexed, foreign key |
| `created_at`   | datetime    | not null              |
| `updated_at`   | datetime    | not null              |
* `campsite_id` references to the campsite that the tag attached to 
* `tag_id` references to the tag for that campsite
* indexed on `[:campsite_id, :tag_id], unique: true`
***

# `tags`
| column name    | data type   | details           |
|----------------|-------------|-------------------|
| `id`           | integer     | not null, primary key          |
| `name`     | string      | not null          |
| `category_id`  | integer     | not null, indexed, foreign key |
| `created_at`   | datetime    | not null          |
| `updated_at`   | datetime    | not null          |
* `category_id` references to categories that the tag belongs to
* index on `category_id`

***

# `categories`
| column name    | data type   | details   |
|----------------|-------------|-----------|
| `id`           | integer     | not null, primary key  |
| `name`         | string      | not null  |
| `created_at`   | datetime    | not null  |
| `updated_at`   | datetime    | not null  |
* `name` inclusion: {in: ['Activities, 'Amenities', 'Terrain']}