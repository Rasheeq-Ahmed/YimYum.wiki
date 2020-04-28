# YimYum


## users

| Column        | Data Type     |details|
| ------------- |:-------------:| -----:|
| `id`            | integer       | not null,primary key|
| `username`     | string      |   not null, indexed unique |
| `email`    | string      |   not null, indexed unique |
| `name` | string      |   not null|
| `bio`    | string      |   optional |
| `password_digest` | string      |   not null|
| `session_token`     | string      |   not null, indexed unique |
| `created_at` | datetime      |   not null|
| `updated_at` | datetime      |   not null|

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## videos

| Column        | Data Type     |details|
| ------------- |:-------------:| -----:|
| `id`            | integer       | not null, primary key|
| `caption`     | string      |   not null |
| `creator_id`     | integer      |   not null, indexed, foreign key |
| `created_at` | datetime      |   not null|
| `updated_at` | datetime      |   not null|

* `creator_id` references `users`
* index on `creator_id`

## comments

| Column        | Data Type     |details|
| ------------- |:-------------:| -----:|
| `id`            | integer       | not null, primary key|
| `body`     | string      |   not null |
| `author_id`     | integer      |   not null, indexed, foreign key |
| `video_id`     | integer      |   not null, indexed, foreign key |
| `created_at` | datetime      |   not null|
| `updated_at` | datetime      |   not null|

* `author_id` references `users`
* `video_id` references `videos`

## likes

| Column        | Data Type     |details|
| ------------- |:-------------:| -----:|
| `id`            | integer       | not null, primary key|
| `user_id`     | integer      |   not null, indexed, foreign key |
| `video_id`     | integer      |   not null, indexed, foreign key |
| `created_at` | datetime      |   not null|
| `updated_at` | datetime      |   not null|

* `user_id` references `users`
* `video_id` references `videos`
* index on `[:user_id, :video_id], unique: true`
