# HTML
* `Get /` - Frontend Index

# API Endpoints

## users
* `Get /api/users/:user_id` - returns user profile page information (reservations, reviews)
* `Post /api/users` - Sign up


## session
* `Get /api/session` - restore session
* `Post /api/session` - login
* `Delete /api/session` - logout

## listings
* `Get /api/listings` - returns all listings (filtered by data/params)
* `Get /api/listings/:listing_id` - returns a single listing

## reservations
* `Post /api/reservations/` - creates a reservation
* `Patch /api/reservations/:reservation_id` - edits a reservation
* `Delete /api/reservations/:reservation_id` - deletes a reservation

## reviews
* `Post /api/listings/id/reviews` - creates a review
* `Patch /api/listings/id/reviews/:review_id` - edits a review
* `Delete /api/listings/id/reviews/:review_id` - removes a review