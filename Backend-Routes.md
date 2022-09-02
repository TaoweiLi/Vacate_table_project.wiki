## Backend Routes

## HTML
* `GET /` - `StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users/:id` - returns the user information
* `GET /api/users/:id/reservations` - show user's all the reservations
* `GET /api/users/:id/reviews` - show user's all the reviews
* `POST /api/users` - sign up
* `PATCH /api/users/:id` - update account
* `DELETE /api/users/:id` - delete account


### `session`
* `GET /api/session` - current user
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `restaurants`
* `GET /api/restaurants` - show all the restaurants
* `GET /api/restaurants/:id` - show a specific restaurant

### `reservations`
* `POST /api/reservation` - create a reservation
* `PATCH /api/reservations/:id` - edit a reservation
* `DELETE /api/reservations/:id` - cancel a reservation

### `reviews`
* `GET /api/restaurants/:id/reviews` - show all the reviews of the specific restaurant
* `POST /api/reviews` - create a restaurant review
* `DELETE /api/reviews/:id` - delete a restaurant review
* `PATCH /api/reviews/:id` - edit a restaurant review
