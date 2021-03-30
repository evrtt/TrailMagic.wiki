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
| `map_id`      | integer   | not null, indexed         |
| `created_at`  | datetime  | not null                  |
| `updated_at`  | datetime  | not null                  |
* index on `locale` with `unique: true`
* `map_id` references `map`
* index on `map_id`
***


## `trail`
A `trail` is a trail guide with a description, a difficulty rating, the trails length, a trails estimated completion time, a `map` with the `trail_route`

| **column name**  | data type | details                         |
|------------------|-----------|---------------------------------|
| `id`             | integer   | not null, primary key           |
| `title`          | string    | not null, indexed               |
| `locale_id`      | integer   | not null, indexed               |
| `map_id`         | integer   | not null, indexed               |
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

## `map`
A `map` can either show many `trail`s in a locale or can show one `trail`. A map contains the information needed to render the portion of a map API that shows a `locale` with `trail`s or a `trail`

| **column name** | data type | details               |
|-----------------|-----------|-----------------------|
| `id`            | integer   | not null, primary key |
| `lat`           | float     | not null              |
| `long`          | float     | not null              |
| `zoom`          | float     | not null              |
| `locale_id`     | integer   | index                 |
| `trail_id`      | integer   | index                 |
| `created_at`    | datetime  | not null              |
| `updated_at`    | datetime  | not null              |
* `locale_id` references `locale`
* index on `locale_id`
* `trail_id` references `trail`
* index on `trail_id`
* can either belong to `locale_id` or `trail_id`
***


## `trail_route`
A `trail_map` has information to render a trail's route as a line on a map
| **column name** | data type | details               |
|-----------------|-----------|-----------------------|
| `id`            | integer   | not null, primary key |
| `start_lat`     | float     | not null              |
| `start_long`    | float     | not null              |
| `path`          | float     | not null              |
| `map_id`        | integer   | not null, index       |
| `created_at`    | datetime  | not null              |
| `updated_at`    | datetime  | not null              |
`map_id` references `map`
index on `map_id`
***


## `waypoint`
A `waypoint` is a location along a `trail_route` that contains some text and or photos specific to that location
| **column name** | data type | details               |
|-----------------|-----------|-----------------------|
| `id`            | integer   | not null, primary key |
| `lat`           | float     | not null              |
| `long`          | float     | not null              |
| `trail_route_id`| integer   | not null, indexed     |
| `body`          | text      |                       |
| `created_at`    | datetime  | not null              |
| `updated_at`    | datetime  | not null              |
* `trail_map_id` references `trail_map`
* index on `trail_map_id`
***


## `trip_review`
A `trip_review` is a body of text that a user can leave on a `trail`'s page describing the trail in their own words
| **column name** | data type | details               |
|-----------------|-----------|-----------------------|
| `id`            | integer   | not null, primary key |
| `body`          | text      | not null              |
| `user_id`       | integer   | not null, indexed     |
| `trail_id`      | integer   | not null, indexed     |
| `trip_date`     | datetime  |                       |
| `created_at`    | datetime  | not null              |
| `updated_at`    | datetime  | not null              |
* `user_id` references `user`
* index on `user`
* `trail_id` references `trail`
* index on `trail_id`
* `trip_date` is optional
*

***


## `comment`
A `comment` is a body of text that a `user` can attach to a `trip_report` or a `waypoint` as a reponse
| **column name**  | data type | details               |
|------------------|-----------|-----------------------|
| `id`             | integer   | not null, primary key |
| `body`           | text      | not null              |
| `user_id`        | integer   | not null, indexed     |
| `waypoint_id`    | integer   | indexed               |
| `trip_report_id` | integer   | indexed               |
| `created_at`     | datetime  | not null              |
| `updated_at`     | datetime  | not null              |
* `user_id` references `user`
* index on `user_id`
* `waypoint_id` references `waypoint`
* index on `waypoint_id`
* `trip_report_id` references `trip_report`
* index on `trip_report_id`
* comment can either belong to a `trip_report` or a `waypoint_id`

