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

### `lists`
* `GET /api/lists/:id` : get some list with the given id

### `lists_media`
* `GET /api/lists_media` : get all the media items in the current list (based on current user)
* `POST /api/lists_media/:id` : add media with the given id to the current list (based on current user)
* `DELETE /api/lists_media/:id` : delete media with the given id from the current list (based on current user)

### `genres`
* `GET /api/genres/:id` : gets the genre with the given id, along with all the media for that genre