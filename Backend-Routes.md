## HTML 
* `GET / StaticPagesController#root`

## API Endpoints

### `users` 
* `POST /api/users` - sign up a user

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `videos`
*  `GET /api/videos` - get videos in database
* `GET /api/videos/:id` - get a specific video in database
* `POST /api/videos` - (admin only) upload a video to the database
* `PATCH /api/videos/:id` - (admin only) update a video from the database
* `DELETE /api/videos/:id` - (admin only) delete a video from the database

### `playlists`
* `GET /api/playlists` - fetch a user's playlists
* `GET /api/playlists/:id` - fetch a user's playlist
* `POST /api/playlists` - create a playlist
* `PATCH /api/playlists/:id` - edit the playlist 
* `DELETE /api/playlists/:id` - delete the playlist