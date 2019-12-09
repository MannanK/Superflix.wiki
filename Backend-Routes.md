# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `POST /api/users` : sign up

### `media`
* `GET /api/media` : get all media
* `GET /api/media/:id` : get some media with the given id

### `session`
* `POST /api/session` : login
* `DELETE /api/session` : logout

### `lists_media`
* `GET /api/users/:user_id/media` : get all the media items for the current user
* `POST /api/users/:user_id/media/:media_id` : add media with the given id to the current user's list
* `DELETE /api/users/:user_id/media/:media_id` : delete media with the given id from the current user's list

### `genres`
* `GET /api/genres` : gets all the genres
* `GET /api/genres/:id` : gets the genre with the given id, along with all the media for that genre