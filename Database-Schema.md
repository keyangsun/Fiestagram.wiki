### `Users`

| column name | Data Type | Details |
|-------------|-----------|---------|
|     `id`    |  integer  | not null, primary key |
| `username`  |  string   | not null, indexed, unique |
|   `email`   |  string   | not null, indexed, unique |
| `password_digest`| string | not null |
| `session_token`  | string | not null, indexed, unique |
| `created_at` | datetime | not null | 
| `updated_at` | datetime | not null |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

### `Comments`

| column name | Data Type | Details |
|-------------|-----------|---------|
|     `id`    |  integer  | not null, primary key |
|  `user_id`  | integer   | not null, foreign key | 
|  `post_id` | integer   | not null, foreign key |
|`parent_commment_id`| integer| foreign key |
|  `content`  | text      | not null | 
| `created_at` | datetime | not null | 
| `updated_at` | datetime | not null |

* `user_id` references `users`
* `post_id` references `posts`
* `parent_comment_id` references `comments` 

### `Likes`

| column name | Data Type | Details |
|-------------|-----------|---------|
|     `id`    |  integer  | not null, primary key |
|  `post_id` | integer   | not null, indexed, foreign key |
|  `user_id`  | integer   | not null, indexed, foreign key | 
| `created_at` | datetime | not null | 
| `updated_at` | datetime | not null |

* `user_id` references `users`
* `post_id` references `posts`
* index on `[user_id, photo_id], unique: true`

### `Follows`

| column name | Data Type | Details |
|-------------|-----------|---------|
|     `id`    |  integer  | not null, primary key |
|  `user_id`  | integer   | not null, indexed, foreign key | 
|`follower_id`|  integer  | not null, indexed, foreign key | 
| `created_at` | datetime | not null | 
| `updated_at` | datetime | not null |

* `user_id` references `users`
* `follower_id` references `users`
* index on `[user_id, follower_id], unique: true`
* index on `user_id`

### `Posts`

| column name | Data Type | Details |
|-------------|-----------|---------|
|     `id`    |  integer  | not null, primary key |
|  `user_id`  | integer   | not null, indexed, foreign key | 
| `location`  | string    |  | 
| `caption`   | text      |  | 
| `created_at` | datetime | not null | 
| `updated_at` | datetime | not null | 

* `user_id` references `users`
* index on `user_id`