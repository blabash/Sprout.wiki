# `users`
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed         |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `username`, unique: true
* index on `session_token`, unique: true

# `posts`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`           | integer   | not null, primary key          |
| `user_id`      | string    | not null, indexed, foreign_key |
| `title`        | string    |                                |
| `type`         | string    | not null                       |
| `body`         | text      |                                |
| `created_at`   | datetime  | not null                       |
| `updated_at`   | datetime  | not null                       |
* index on `user_id`

# `likes`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`      | integer   | not null, indexed, primary key |
| `user_id`      | integer   | not null, indexed, foreign key |
| `post_id`      | integer   | not null, indexed, foreign key |
| `created_at`   | datetime  | not null                       |
| `updated_at`   | datetime  | not null                       |
* index on `[:user_id, :post_id]`: unique: true

# `follows`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`      | integer   | not null, indexed, primary key |
| `user_id`      | integer   | not null, indexed, foreign key |
| `follower_id`  | integer   | not null, indexed, foreign key |
| `created_at`   | datetime  | not null                       |
| `updated_at`   | datetime  | not null                       |
* index on `user_id`: unique: true
* index on `follower_id`: unique: true


