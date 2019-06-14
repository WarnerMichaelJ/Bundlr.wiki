Welcome to the Final_Project_Repo wiki!


# Database Schema
## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`


## `blogs`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `author_id`   | integer    | not null, indexed, foreign key |
| `name`           | string    | not null|         
| `description`           | text    |   |         
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
+ `author_id` references `users`




## `posts`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `title`        | string    | not null |
| `body`           | text    | not null |         
| `author_id`   | integer    | not null, indexed, foreign key |
| `blog_id`   | integer    | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
+ `author_id` references `users`
+ index on `author_id`
+ `blog_id` references `blogs`
+ index on `blog_id`


## `likes`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `user_id`        | integer    | not null, indexed, foreign key |
| `post_id`           | integer    | not null, indexed, foreign key |         
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
+ `user_id` references `users`
+ `post_id` references ‘posts’ 


## `follows`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `user_id`        | integer    | not null, indexed, foreign key |
| `blog_id`           | integer    | not null, indexed, foreign key |         
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
+ `user_id` references `users`
+ `blog_id` references ‘blogs’ 

