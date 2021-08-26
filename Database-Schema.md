# Postgres Database Schema

## `Users`

| column name | data type | details |
| ----------- | --------- | --------|
| `id`          | id        | not null, primary key|
| `username`    | string    | not null, indexed, unique |
| `email`       | string    | not null, indexed, unique |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

## `Likes`

| column name | data type | details |
| ----------- | --------- | --------|
| `id`          | id        | not null, primary key|
| `user_id`    | integer   | not null, indexed, foreign key |
| `photo_id`       | integer    | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

- index on [:photo_id, :user_id], unique: true

## `Comments`

| column name | data type | details |
| ----------- | --------- | --------|
| `id`          | id        | not null, primary key|
| `user_id`    | integer   | not null, indexed, foreign key |
| `photo_id`   | integer    | not null, indexed, foreign key |
| `comment`    | text | not null, indexed |
| `comment_id` | integer | index, foreign key|
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

- comment can be a reply to another comment


## `Follows`

| column name | data type | details |
| ----------- | --------- | --------|
| `id`          | id        | not null, primary key|
| `user_id`    | integer   | not null, indexed, foreign key |
| `follower_id`| integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

- index on [user_id, follower_id], unique: true