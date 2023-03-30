# HTML
* `Get /` - Frontend Index

# API Endpoints

## users
* `Get /api/users/:userId` - returns user profile page information (reservations, reviews)
* `Post /api/users` - Sign up


## session
* `Get /api/session` - restore session
* `Post /api/session` - login
* `Delete /api/session` - logout

## listings
* `Get /api/listings` - returns all listings (filtered by data/params)
* `Get /api/listings/:ListingId` - returns a single listing

## reservations
* `Post /api/reservations/:reservationId` - creates a reservation
* `Patch /api/reservations/:reservationId` - edits a reservation
* `Delete /api/reservations/:reservationId` - deletes a reservation

## reviews
* `Post /api/listings/id/reviews` - creates a review
* `Patch /api/listings/id/reviews/:reviewId` - edits a review
* `Delete /api/listings/id/reviews/:reviewId` - removes a review