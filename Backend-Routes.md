# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users/` - retrieves user information
* `POST /api/users` - create a new user

### `session`
* `POST /api/session` - log in user
* `DELETE /api/session` - log out user

### `videos`
* `GET /api/videos` - returns video feed
* `GET /api/:user_id/videos` - returns a user's videos
* `POST /api/videos/:video_id` - create a video
* `DELETE /api/videos/:video_id` - delete a video

### `comments`
* `GET /api/videos/:video_id/comments` - returns all comments on a video
* `POST /api/videos/:video_id/comments` - create a new comment on a video
* `DELETE /api/videos/:video_id/comments/:comment_id` - delete a comment on a video

### `likes`
* `POST /api/videos/:video_id/likes` - likes a video
* `DELETE /api/videos/:video_id/likes` - unlikes a video
