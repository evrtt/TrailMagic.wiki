## HTML 
* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`

* `POST /api/users` - new user sign up

### `session`

* `POST /api/session` - login
* `DELETE /api/session` - logout

### `locale`

* `GET /api/locales/` - returns relevant locales (filtered by `data`)
* `GET /api/locales/:id` - returns locale and associated trails

### `trail`

* `GET /api/trails/` - returns relevant trails (filtered by `data`)
* `GET /api/trails/:id` - returns trail and associated waypoints

### `waypoint`

* `GET /api/waypoints/:id` - returns waypoint
* `POST /api/waypoints` - creates a waypoint
* `PATCH /api/waypoints/:id` - edit a waypoint
* `DELETE /api/waypoints/:id` - delete a waypoint

### `review`

* `POST /api/reviews` - creates a review
* `PATCH /api/reviews/:id` - edit a review
* `DELETE /api/reviews/:id` - delete a review