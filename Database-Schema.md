# Database Schema

## users
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique:true`

## projects
| column name         | data type | details                                   |
|---------------------|-----------|-------------------------------------------|
| `id`                | integer   | not null, primary key                     |
| `user_id`           | integer   | not null, indexed, unique, foreign key    |
| `category_id`       | integer   | not null, indexed, foreign key            |
| `title`             | string    | not null                                  |
| `created_at`        | datetime  | not null                                  |
| `updated_at`        | datetime  | not null                                  |
* `user_id` references `users`
* index on `user_id, unique: true`

## project steps
| column name       | data type | details                          |
|-------------------|-----------|----------------------------------|
| `id`              | integer   | not null, primary key            |
| `project_id`      | integer   | not null, foreign key, indexed   |
| `heading`         | stirng    | not null                         |
| `body`            | text.     | not null                         | 
| `created_at`      | datetime  | not null                         |
| `updated_at`      | datetime  | not null                         |

## comments
| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `project_id`      | integer   | not null, indexed, foreign key |
| `body`            | text      | not null                       |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |
* ploymorphic for projects, steps or comment replies
* `user_id` refferences `users`
* `project_id` refferences `projects`

## category 
| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| `id`             | integer   | not null, primary key          |
| `type_name`      | string    | not null                       |
| `created_at`     | datetime  | not null                       |
| `updated_at`     | datetime  | not null                       |


