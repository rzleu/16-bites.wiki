# Postgres Database Schema

### `users`

| column name | data type | details |
| ----------- | --------- | --------|
| `id`          | id        | not null, primary key|
| `username`    | string    | not null, indexed, unique |
| `email`       | string    | not null, indexed, unique |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

### `follows`

| column name | data type | details |
| ----------- | --------- | --------|
| `id`          | id        | not null, primary key|
| `user_id`    | integer   | not null, indexed, foreign key |
| `follower_id`| integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

- index on `[user_id, follower_id], unique: true`
- foreign key `user_id` refers to a `user`
- foreign key `follower_id` refers to a `user`

## Bonus

### `comments`

| column name | data type | details |
| ----------- | --------- | --------|
| `id`          | id        | not null, primary key|
| `user_id`    | integer   | not null, indexed, foreign key |
| `photo_id`   | integer    | not null, indexed, foreign key |
| `comment`    | text | not null, indexed |
| `comment_id` | integer | index, foreign key|
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

- foreign key `user_id` refers to a `user`
- foreign key `photo_id` refers to a `photo` (photos through AWS so we'll see)
- comment can be a reply to another comment

### `likes`

| column name | data type | details |
| ----------- | --------- | --------|
| `id`          | id        | not null, primary key|
| `user_id`    | integer   | not null, indexed, foreign key |
| `photo_id`       | integer    | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

- foreign key `user_id` references a `user`
- foreign key `photo_id` references a `photo`
- index on `[:photo_id, :user_id], unique: true`