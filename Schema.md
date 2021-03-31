# Schema
***


## `user`

| **column name**     | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `trailname`       | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on `trailname` with `unique: true`
* index on `email` with `unique: true`
* index on `session_token` with `unique: true`
***


## `locale`
A `locale` is a searchable location where one or more `trail`s can be found

| **column name** | data type | details                   |
|---------------|-----------|---------------------------|
| `id`          | integer   | not null, primary key     |
| `locale`      | string    | not null, indexed, unique |
| `created_at`  | datetime  | not null                  |
| `updated_at`  | datetime  | not null                  |
* index on `locale` with `unique: true`
***


## `trail`
A `trail` is a trail guide with a description, a difficulty rating, the trails length, a trails estimated completion time, and a map of the `trail_route`

| **column name**  | data type | details                         |
|------------------|-----------|---------------------------------|
| `id`             | integer   | not null, primary key           |
| `title`          | string    | not null, indexed               |
| `locale_id`      | integer   | not null, indexed               |
| `lat`            | float     | not null                        |
| `long`           | float     | not null                        |
| `difficulty`     | string    | in ["hard", "moderate", "easy"] |
| `length`         | float     | not null                        |
| `description`    | text      | not null                        |
| `estimated_time` | float     | not null                        |
| `created_at`     | datetime  | not null                        |
| `updated_at`     | datetime  | not null                        |
* index on `title`
* `locale_id` references `locale`
* index on `locale_id`
* `map_id` references `map`
***

## `trail_save`
A `trail_save` is an association between a `user` and a `trail` indicating that the `user` has saved the `trail`
| **column name** | data type | details               |
|-----------------|-----------|-----------------------|
| `id`            | integer   | not null, primary key |
| `user_id`       | integer   | not null, indexed     |
| `trail_id`      | integer   | not null, indexed     |
| `completed`     | boolean   | in [true, false]      |
| `created_at`    | datetime  | not null              |
| `updated_at`    | datetime  | not null              |
* `user_id` references `user`
* index on `user_id`
* `trail_id` references `trail`
* index on `trail`
* a 'user can be associated with multiple `trail`s and vice versa


## `waypoint`
A `waypoint` is a location along a `trail_route` that contains some text and or photos specific to that location
| **column name** | data type | details               |
|-----------------|-----------|-----------------------|
| `id`            | integer   | not null, primary key |
| `lat`           | float     | not null              |
| `long`          | float     | not null              |
| `trail_id`      | integer   | not null, indexed     |
| `body`          | text      | not null              |
| `created_at`    | datetime  | not null              |
| `updated_at`    | datetime  | not null              |
* `trail_id` references `trail_id`
* index on `trail_id`
***


## `review`
A `review` is a body of text that a user can leave on a `trail`'s page describing the trail in their own words
| **column name** | data type | details               |
|-----------------|-----------|-----------------------|
| `id`            | integer   | not null, primary key |
| `body`          | text      | not null              |
| `rating`        | ingeger   |                       | 
| `author_id`     | integer   | not null, indexed     |
| `trail_id`      | integer   | not null, indexed     |
| `created_at`    | datetime  | not null              |
| `updated_at`    | datetime  | not null              |
* `author_id` references `user`
* index on `author_id`
* `trail_id` references `trail`
* index on `trail_id`
* `rating` is optional

***


## `comment`
A `comment` is a body of text that a `user` can write in response to a `review` or a `waypoint`.
| **column name**  | data type | details               |
|------------------|-----------|-----------------------|
| `id`             | integer   | not null, primary key |
| `body`           | text      | not null              |
| `author_id`      | integer   | not null, indexed     |
| `waypoint_id`    | integer   | indexed               |
| `trip_report_id` | integer   | indexed               |
| `created_at`     | datetime  | not null              |
| `updated_at`     | datetime  | not null              |
* `author_id` references `user`
* index on `author_id`
* `waypoint_id` references `waypoint`
* index on `waypoint_id`
* `review_id` references `review`
* index on `review_id`
* comment can either belong to a `review` or a `waypoint_id`

