## `users`

| Column Name      | Data Type | Details                   |
| ---------------- | --------- | ------------------------- |
| `id`             | integer   | not null, primary key     |
| `email`          | string    | not null, indexed, unique |
| `username`       | string    | not null, indexed, unique |
| `password_digest`| string    | not null                  |
| `session_token`  | string    | not null, indexed, unique |
| `first_name`     | string    | not null                  |
| `last_name`      | string    | not null                  |
| `profile_url`    | string    | optional                  |
| `created_at`     | datetime  | not null                  |
| `updated_at`     | datetime  | not null                  |

## `photos`

| Column Name      | Data Type | Details                        |
| ---------------- | --------- | ------------------------------ |
| `id`             | integer   | not null, primary key          |
| `title`          | string    | not null                       |
| `description`    | text      | optional                       |
| `user_id`        | integer   | not null, foreign key, indexed |
| `photo_url`      | string    | not null                       |
| `created_at`     | datetime  | not null                       |
| `updated_at`     | datetime  | not null                       |

## `albums`

| Column Name      | Data Type | Details                        |
| ---------------- | --------- |  ----------------------------- |
| `id`             | integer   | not null, primary key          |
| `title`          | string    | not null, indexed              |
| `description`    | text      | optional                       |
| `user_id`        | integer   | not null, foreign key, indexed |
| `cover_url`      | string    | optional                       |
| `created_at`     | datetime  | not null                       |
| `updated_at`     | datetime  | not null                       |


## `album_photos`

| Column Name      | Data Type | Details                        |
| ---------------- | --------- | ------------------------------ |
| `id`             | integer   | not null, primary key          |
| `album_id`       | integer   | not null, foreign key, indexed |
| `photo_id`       | integer   | not null, foreign key, indexed |
| `created_at`     | datetime  | not null                       |
| `updated_at`     | datetime  | not null                       |

## `comments`

| Column Name      | Data Type | Details                        |
| ---------------- | --------- | ------------------------------ |
| `id`             | integer   | not null, primary key          |
| `body`           | string    | not null                       |
| `user_id`        | integer   | not null, foreign key, indexed |
| `photo_id`       | integer   | not null, foreign key, indexed |
| `created_at`     | datetime  | not null                       |
| `updated_at`     | datetime  | not null                       |

## `tags`

| Column Name      | Data Type | Details                        |
| ---------------- | --------- | ------------------------------ |
| `id`             | integer   | not null, primary key          |
| `body`           | string    | not null                       |
| `photo_id`       | integer   | not null, foreign key, indexed |
| `created_at`     | datetime  | not null                       |
| `updated_at`     | datetime  | not null                       |

## `taggings`

| Column Name      | Data Type | Details                        |
| ---------------- | --------- | ------------------------------ |
| `id`             | integer   | not null, primary key          |
| `tag_id`         | integer   | not null, foreign key, indexed |
| `photo_id`       | integer   | not null, foreign key, indexed |
| `created_at`     | datetime  | not null                       |
| `updated_at`     | datetime  | not null                       |