## Backend Routes

## HTML
* `GET /` - `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users/:id` - returns the user information of displayed comments, reserved restaurants, and saved restaurants
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `restaurants`
* `GET /api/restaurants` - list out all the restaurants available for reservation (filtered by `data`/`params`)
* `GET /api/restaurants/:id` - returns specific restaurant(along with relevant comments)

### `reservations`
* `POST /api/reservations` - create a reservation
* `PATCH /api/reservations/:id` - edit a reservation
* `DELETE /api/reservations/:id` - cancel a reservation

### `reviews`
* `POST /api/reviews` - create a restaurant review
* `DELETE /api/reviews/:id` - delete a restaurant review
* `PATCH /api/reviews/:id` - edit a restaurant review
