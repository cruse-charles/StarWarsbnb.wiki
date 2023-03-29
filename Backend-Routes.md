## Users
* `Get /api/users/id` - returns user profile page information (reservations, reviews)
* `Post /api/users` - Sign up


## Session
* `Get /api/session` - restore session
* `Post /api/session` - login
* `Delete /api/session` - logout

## Listings
* `Get /api/listings` - returns all listings (filtered by data/params)
* `Get /api/listings/id` - returns a single listing

## Reservations
* `Get /api/users/id/reservations` - returns all reservations current and previous for the user
* `Post /api/users/id/reservations/id` - creates a reservation
* `Patch /api/users/id/reservations/id` - edits a reservation
* `Delete /api/users/id/reservations/id` - deletes a reservation

## Reviews
* `Post /api/listings/id/reviews` - creates a review
* `Get /api/listings/id/reviews/id` - returns reviews for a listing
* `Patch /api/listings/id/reviews/id` - edits a review
* `Delete /api/listings/id/reviews/id` - removes a review