# Database Schema
## `users`
|column name|data type| details|
|-|-|-|
|`id`|integer|not null, primary key|
|`username`|string|not null, indexed, unique|
|`email`|string|not null, indexed, unique|
|`password_digest`|string|not null|
|`session_token`|string|not null, indexed, unique|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
- index on `username, unique: true`
- index on `email, unique: true`
- index on `session_token, unique: true`

## `movies`
|column name|data type| details|
|-|-|-|
|`id`|integer|not null, primary key|
|`title`|string|not null, indexed|
|`genre`|string|not null, indexed|
|`body`|string|not null|
|`year`|integer|not null|
|`length`|integer|not null|
|`rating`|string|not null|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
- index on `title`
- index on `genre`


## `my_list`
|column name|data type| details|
|-|-|-|
|`id`|integer|not null, primary key|
|`user_id`|integer|not null, indexed, unique, foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
- `user_id` references `users`
- index on `user_id, unique: true`

## `my_list_item`
|column name|data type| details|
|-|-|-|
|`id`|integer|not null, primary key|
|`list_id`|integer|not null, indexed, foreign key|
|`movie_id`|integer|not null, foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
- `list_id` references `my_list`
- `movie_id` references `movies`
- index on `list_id`

## `likes`
|column name|data type| details|
|-|-|-|
|`id`|integer|not null, primary key|
|`user_id`|integer|not null, indexed, unique, foreign key|
|`movie_id`|integer|not null, indexed, foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
- `user_id` references `users`
- `movie_id` references `movies`
- index on `[:user_id, :movie_id], unique:true`

