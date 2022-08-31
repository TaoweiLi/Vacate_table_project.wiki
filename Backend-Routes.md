## Backend Routes

## HTML
* `GET /` - `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users/:id` - returns the user information of displayed comments, reserved restaurants, and saved restaurants
* `POST /api/users` - sign up
* `PATCH /api/users/:id` - update account
* `DELETE /api/users/:id` - delete account


### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `restaurants`
* `GET /api/restaurants` - list out all the restaurants available for reservation (filtered by `data`/`params`)
* `GET /api/restaurants/:id` - returns specific restaurant(along with relevant reviews)

### `reservations`
* `GET /api/users/:id/reservations` - show user's all the reservations
* `POST /api/reservation` - create a reservation
* `PATCH /api/reservations/:id` - edit a reservation
* `DELETE /api/reservations/:id` - cancel a reservation

### `reviews`
* `GET /api/users/:id/reviews` - show user's all the reviews
* `GET /api/restaurants/:id/reviews` - show all the reviews of the specific restaurant
* `POST /api/reviews` - create a restaurant review
* `DELETE /api/reviews/:id` - delete a restaurant review
* `PATCH /api/reviews/:id` - edit a restaurant review
