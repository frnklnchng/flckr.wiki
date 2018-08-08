## `users`

| Column Name      | Data Type | Details                        |
| ---------------- | --------- | ------------------------------ |
| `id`             | integer   | not null, primary key          |
| `email`          | string    | not null, indexed, unique      |
| `username`       | string    | not null, indexed, unique      |
| `password_digest`| string    | not null                       |
| `session_token`  | string    | not null, indexed, unique      |
| `first_name`     | string    | not null                       |
| `last_name`      | string    | not null                       |
| `profile_url`    | string    | optional                       |
| `created_at`     | datetime  | not null                       |
| `updated_at`     | datetime  | not null                       |

- index on `email, unique: true`
- index on `username, unique: true`
- index on `session_token, unique: true`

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

- `user_id` references `users`
- index on `user_id`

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

- `user_id` references `users`
- index on `title`
- index on `user_id`

## `album_photos`

| Column Name      | Data Type | Details                        |
| ---------------- | --------- | ------------------------------ |
| `id`             | integer   | not null, primary key          |
| `album_id`       | integer   | not null, foreign key, indexed |
| `photo_id`       | integer   | not null, foreign key, indexed |
| `created_at`     | datetime  | not null                       |
| `updated_at`     | datetime  | not null                       |

- `album_id` references `albums`
- `photo_id` references `photos`
- index on `album_id`
- index on `photo_id`
- index on `[:album_id, :photo_id], unique: true`

## `comments`

| Column Name      | Data Type | Details                        |
| ---------------- | --------- | ------------------------------ |
| `id`             | integer   | not null, primary key          |
| `body`           | string    | not null                       |
| `user_id`        | integer   | not null, foreign key, indexed |
| `photo_id`       | integer   | not null, foreign key, indexed |
| `created_at`     | datetime  | not null                       |
| `updated_at`     | datetime  | not null                       |

- `user_id` references `users`
- `photo_id` references `photos`
- index on `user_id`
- index on `photo_id`

## `tags`

| Column Name      | Data Type | Details                        |
| ---------------- | --------- | ------------------------------ |
| `id`             | integer   | not null, primary key          |
| `body`           | string    | not null, indexed, unique      |
| `created_at`     | datetime  | not null                       |
| `updated_at`     | datetime  | not null                       |

- index on `body, unique: true`

## `taggings`

| Column Name      | Data Type | Details                        |
| ---------------- | --------- | ------------------------------ |
| `id`             | integer   | not null, primary key          |
| `tag_id`         | integer   | not null, foreign key, indexed |
| `photo_id`       | integer   | not null, foreign key, indexed |
| `created_at`     | datetime  | not null                       |
| `updated_at`     | datetime  | not null                       |

- `tag_id` references `tags`
- `photo_id` references `photos`
- index on `tag_id`
- index on `photo_id`
- index on `[:tag_id, :photo_id], unique: true`
