# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    |          |
| `email`           | string    | not null, indexed, unique |
| `img_url`         | string    | not null                  |             
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ username is optional
  + if the user didn't enter anything for username, username will be set to the email
+ if a user doesn't upload an avatar image, a default image will be used for `img_url`

## `lists`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `name`               | string    | not null                       |
| `user_id`          | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `user_id` references `users`
+ index on `user_id`

## `tasks`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `title`              | string   | not null         |
| `completed`              | boolean   | not null         |
| `trash`              | boolean   | not null         |
| `description`              | string   |          |
| `due_date`              | datetime  |        |
| `user_id`         | integer   | not null, indexed, foreign key |
| `list_id`        | integer   | not null, indexed, foreign key |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `list_id` references `lists`
+ index on `[:user_id, :list_id]`
+ A new task has default false value for 'completed' and 'trash' once created.

## `tags`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `name`               | string    | not null, indexed              |
| `task_id`                 | integer   | not null          |
| `user_id`                 | integer   | not null, indexed          |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ index on `name`

## `add_tags`
`add_tags` is a joins table between `tasks` and `tags`. A task can have many tags.

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| id           | integer   | not null, primary key          |
| task_id      | integer    | not null, indexed, foreign key |
| tag_id       | integer   | not null, indexed, foreign key |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |

+ `task_id` references `deck`
+ `tag_id` references `tag`
+ index on `[:task_id, :tag_id]`
