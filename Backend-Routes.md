## Users
* `Get /api/users/id` - returns user profile page information
* `Post /api/users` - Sign up


## Session
* `Get /api/session` - restore session
* `Post /api/session` - login
* `Delete /api/session` - logout

## Listings
* `Get /api/listings` - returns all listings (filtered by data/params)
* `Get /api/listings/id` - returns a single listing

## Reservations
* `Get /api/users/reservations` - returns all reservations current and previous for the user
* `Patch /api/users/reservations/id` - edits a reservation
* `Delete /api/users/reservations/id` - deletes a reservation

## Reviews
