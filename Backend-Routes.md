## HTML
* `GET /StaticPagesController#root`

## API Endpoints

### `users`
* `POST /api/users` - Create new account
* `GET /api/users/:id` - Retrieve user by `id`

### `session`
* `POST /api/session` - Login account
* `DELETE /api/session` - Logout account

### `photos`
* `GET /api/photos` - Retrieve all photos
* `GET /api/photos/:id` - Retrieve photo by `id`
* `POST /api/photos` - Upload a photo
* `PATCH /api/photos/:id` - Edit photo by `id`
* `DELETE /api/photos/:id` - Delete photo by `id`

### `albums`
* `GET /api/albums` - Retrieve all albums
* `GET /api/albums/:id` - Retrieve album by `id`
* `POST /api/albums` - Create an album
* `PATCH /api/albums/:id` - Retrieve album by `id`
* `DELETE /api/albums/:id` - Delete album by `id`

### `comments`
* `POST /api/photos/:id/comments` - Create a comment on a photo
* `PATCH /api/comments/:id` - Edit a comment on a photo
* `DELETE /api/comments/:id` - Delete a comment on photo

### `taggings`
* `POST /api/tags` - Create a tag on a photo
* `DELETE /api/tags` - Delete a tag on a photo
