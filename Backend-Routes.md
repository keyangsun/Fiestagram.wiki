## HTML 
* `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/search/:username`
* `GET /api/users`  
* `POST /api/users` - sign up
* `PATCH /api/users/:id` - editing user bio or email
### `session`
* `POST /api/session` - sign in
* `DELETE /api/session` - sign out
### `posts`
* `GET /api/posts` 
* `GET /api/posts/:id` - fetching a single post
* `POST /api/posts` - creating a new post
* `PATCH /api/posts/:id` - editing an existing post
* `DELETE /api/posts/:id` - deleting an existing post (also deletes associated comments and likes)
### `comments`
* `GET /api/comments`
* `GET /api/comments/:id` - fetching a single comment
* `POST /api/posts/:post_id/comments` - creating a new comment on an existing post
* `DELETE /api/comments/:id` - deleting a comment
### `likes`
* `POST /api/posts/:post_id/likes` - like a post
* `DELETE /api/likes/:id` - unlike a post
### `follows`
* `POST /api/users/:user_id/follows` - follows another user
* `DELETE /api/follows/:id` - unfollows a user

