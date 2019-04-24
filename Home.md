Welcome to the Sprout wiki!

``# Database Schema

User
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary         |
| username        | string    | not null, indexed         |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

Post
| column name  | data type | details           |
|--------------|-----------|-------------------|
| id           | integer   | not null, primary |
| title        | string    |                   |
| body         | text      | not null          |
| created_at   | datetime  | not null          |
| updated_at   | datetime  | not null          |

Follow
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| id           | integer   | not null, primary              |
| user_id      | integer   | not null, indexed, foreign key |
| follower_id  | integer   | not null, indexed, foreign key |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |

Like
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| id           | integer   | not null, primary              |
| user_id      | integer   | not null, indexed, foreign key |
| post_id      | integer   | not null, indexed, foreign key |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |
``
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| id           | integer   | not null, primary              |
| user_id      | integer   | not null, indexed, foreign key |
| post_id      | integer   | not null, indexed, foreign key |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |