# Database Schema
## `users`
| **column name** | **data type** | **details** |
|-----------------|-----------|---------|
| `id`              |  integer | not null, primary key        |
| `username`        |  string  | not null, indexed        |
| `email`           |  string  | not null, indexed, unique        |
| `password_digest` |  string  | not null       |
| `session_token`   |  string  | not null, indexed, unique       |
| `created_at`      | datetime | not null        |
| `updated_at`      | datetime | not null        |
* index on `username, unique: true`
* index on `session_token, unique: true`

## `decks` 
| **column name** | **data type** | **details** |
|-----------------|-----------|---------|
| `id`              |  integer | not null, primary key        |
| `title`        |  string  | not null        |
| `flashcards`        |  text  | not null        |
| `tags` |  string  | not null       |
| `author_id`           |  integer  | not null, indexed, foreign key        |
| `created_at`      | datetime | not null        |
| `updated_at`      | datetime | not null        |
* `author_id` references `users`
* index on `author_id`

## `tags`
| **column name** | **data type** | **details** |
|-----------------|-----------|---------|
| `id`              |  integer | not null, primary key        |
| `user_id`           |  integer  | not null, indexed, foreign key        |
| `deck_id` |  integer  | not null, indexed, foreign key       |
| `subject`        |  string  | not null        |
| `created_at`      | datetime | not null        |
| `updated_at`      | datetime | not null        |
* `user_id` references `users`
* `deck_id` references `decks`
* index on `[:deck_id, :user_id], unique: true`
* index on `:user_id, unique: true`