## HTML
* `GET /StaticPagesController#root`

## API Endpoints

### `users`
* `POST /api/users` - Create new account
* `GET /api/users/:id` - Retrieve user by `id`

### `session`
* `GET /api/session` - Login account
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
* `DELETE /api/albums/:id` - Retrieve album by `id`

### `comments`
* `GET /api/comments` - Retrieve all comments on a photo
* `POST /api/comments` - Create a comment on a photo
* `PATCH /api/comments/:id` - Edit a comment on a photo
* `DELETE /api/comments` - Delete a comment on photo

### `tags`
* `POST /api/tags` - Create a tag on a photo
* `DELETE /api/tags` - Delete a tag on a photo
