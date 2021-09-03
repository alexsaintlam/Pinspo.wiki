## Postgres Database Schema
### Users
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `age`           | integer    |                           |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
  - index on `username, unique: true`
  - index on `email, unique: true`
  - index on `session_token, unique true`

### Pins
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `title`       | string    | not null                       |
| `description` | string    |                                |
| `organized`   | boolean   | not null                       |
| `user_id`     | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
  - index on `user_id`
  - `user_id` references `users`

### Boards
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `name`        | string    | not null                       |
| `description` | string    |                                |
| `public`      | boolean   | not null                       |
| `user_id`     | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
  - index on `user_id`
  - `user_id` references `users`

### Pins_Boards
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `pin_id`      | integer   | not null, indexed     |
| `board_id`    | integer   | not null, indexed, unique    |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |
  - index on `pin_id`
  - index on `[:board_id, :pin_id], unique: true`

### Saves
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `pin_id`      | integer   | not null, indexed     |
| `user_id`    | integer   | not null, indexed, unique    |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |
  - index on `pin_id`
  - index on `[:user_id, :pin_id], unique: true`

### Follows
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `follower_id` | integer   | not null, indexed, foreign key |
| `followed_id` | integer   | not null, indexed, foreign key |
| `created_at`  | timestamp | not null                       |
| `updated_at`  | timestamp | not null                       |
  - index on `follower_id`
  - index on `followed_id`
  - `follower_id` references `users`
  - `followed_id` references `users`

