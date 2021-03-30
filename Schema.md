# Schema

## `user`

| **column name**     | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `trail_name`      | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |


## `locale`

| **Column Name** | data type | details                   |
|---------------|-----------|---------------------------|
| `id`          | integer   | not null, primary key     |
| `locale`      | string    | not null, indexed, unique |
| `created_at`  | datetime  | not null                  |
| `updated_at`  | datetime  | not null                  |

## `trail`

| **Column Name**    | data type | details                         |
|------------------|-----------|---------------------------------|
| `id`             | integer   | not null, primary key           |
| `title`          | string    | not null, indexed               |
| `locale_id`      | integer   | not null, indexed               |
| `mapped_data_id` | integer   | not null,                       |
| `difficulty`     | string    | in ["hard", "moderate", "easy"] |
| `length`         | float     | not null                        |
| `estimated_time` | float     | not null                        |
| `created_at`     | datetime  | not null                        |
| `updated_at`     | datetime  | not null                        |

## `map data`


## `waypoint`

## `trip_review`

## `comment`



