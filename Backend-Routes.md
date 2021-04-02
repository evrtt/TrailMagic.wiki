## HTML 
* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`

* `POST /api/users` - new user sign up

### `session`

* `POST /api/session` - login
* `DELETE /api/session` - logout

### `trail`

* `GET /api/trails/` - returns relevant trails (filtered by `data`)
* `GET /api/trails/:id` - returns trail, associated waypoints and associated reviews

### `waypoint`

* `GET /api/waypoints/:id` - returns waypoint
* `POST /api/waypoints` - creates a waypoint
* `PATCH /api/waypoints/:id` - edit a waypoint
* `DELETE /api/waypoints/:id` - delete a waypoint

### `review`

* `POST /api/reviews` - creates a review
* `PATCH /api/reviews/:id` - edit a review
* `DELETE /api/reviews/:id` - delete a review