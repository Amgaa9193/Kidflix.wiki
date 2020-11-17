# **Postgres Database Schema**

## `users`

| column_name     | data type |            options            |
|-----------------|-----------|:-----------------------------:|
| `id`             |  integer  | null: false                   |
| `email`           |   string  | null: false, unique           |
| `session_token`   |   string  |  null: false, indexed, unique |
| `password_digest` |   string  | null: false                   |
| `created_at`      |    datetime   | null: false                   |
| `updated_at`      |    datetime  | null: false                   |

* index on `session_token unique: true`
* index on `email unique: true`

***

## `movies`

| column_name | data type |            options           |
|-------------|-----------|:----------------------------:|
| `id`          |  integer  | null: false                  |
| `title`       |   string  | null: false                  |
| `year`        |   string  | null: false                  |
| `genre`       |   string  | null: false, indexed         |
| `rating`      |  integer  | null: false                  |
| `created_at` |    datetime   | null: false                  |
| `updated_at`  |    datetime   | null: false                  |

* index on `genre`



***

## `my_lists`

| column_name | data type |   options   |
|-------------|-----------|:-----------:|
| `id`          |  integer  | null: false |
| `user_id` |  integer  | null: false |
| `movie_id`     |  integer  | null: false |
| `created_at`  |    datetime   | null: false |
| `updated_at`  |    datetime   | null: false |

* `movie_id` references `Movies`
* `user_id` references `Users`
* index on `user_id`