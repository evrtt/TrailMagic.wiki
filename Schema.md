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

| **column name**  | data type | details                         |
|------------------|-----------|---------------------------------|
| `id`             | integer   | not null, primary key           |
| `title`          | string    | not null, indexed               |
| `locale_id`      | integer   | not null, indexed               |
| `map_id`         | integer   | not null, indexed               |
| `difficulty`     | string    | in ["hard", "moderate", "easy"] |
| `length`         | float     | not null                        |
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


## `map`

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
***


## `trail_map`
| **column name** | data type | details               |
|-----------------|-----------|-----------------------|
| `id`            | integer   | not null, primary key |
| `start_lat`     | float     | not null              |
| `start_long`    | float     | not null              |
| `path`          | float     | not null              |
| `map_id`        | integer   | index, not null       |
| `created_at`    | datetime  | not null              |
| `updated_at`    | datetime  | not null              |


***


## `waypoint`

| **column name** | data type | details               |
|-----------------|-----------|-----------------------|
| `id`            | integer   | not null, primary key |
| `lat`           | float     | not null              |
| `long`          | float     | not null              |
| `trail_map_id`  | integer   | not null, indexed     |
| `body`          | text      |                       |
| `created_at`    | datetime  | not null              |
| `updated_at`    | datetime  | not null              |

***


## `trip_review`

| **column name** | data type | details               |
|-----------------|-----------|-----------------------|
| `id`            | integer   | not null, primary key |
| `body`          | text      | not null              |
| `user_id`       | integer   | not null, indexed     |
| `trail_id`      | integer   | not null, indexed     |
| `trip_date`     | datetime  |                       |
| `created_at`    | datetime  | not null              |
| `updated_at`    | datetime  | not null              |
***


## `comment`





