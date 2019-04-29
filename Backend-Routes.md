## HTML 
* `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users`
* `POST /api/users`
### `session`
* `POST /api/session`
* `DELETE /api/session`
### `posts`
* `GET /api/posts`
* `GET /api/posts/:id`
* `POST /api/posts`
* `PATCH /api/posts/:id`
* `DELETE /api/posts/:id`
### `comments`
* `GET /api/comments`
* `GET /api/comments/:id`
* `POST /api/posts/:post_id/comments`
* `PATCH /api/comments/:id`
* `DELETE /api/comments/:id`
### `likes`
* `POST /api/posts/:post_id/likes`
* `DELETE /api/likes/:id`
### `followings`
* `POST`
* `DELETE /api/followings/:id`

