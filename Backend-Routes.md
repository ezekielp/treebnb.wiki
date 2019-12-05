## HTML
***
* `GET` / `StaticPagesController#root`

## API Endpoints
***

## `users`
* `POST /api/users` - sign up

## `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

## `treehouses`
* `GET /api/treehouses` - returns relevant treehouses (filtered by `data` / `params`)
* `GET /api/treehouses/:id` - returns a treehouse
* `POST /api/treehouses` - creates a treehouse
* `PATCH /api/treehouses/:id` - edits a treehouse
* `DELETE /api/treehouses/:id` - removes a treehouse

## `bookings`
* `POST /api/bookings` - creates a booking
* `DELETE /api/bookings` - removes a booking

## `reviews`
* `POST /api/reviews` - creates a review
* `PATCH /api/reviews/:id` - edits a review
* `DELETE /api/reviews` - removes a review