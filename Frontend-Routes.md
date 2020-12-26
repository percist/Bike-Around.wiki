# User-facing routes

## `/login`

Log In Page

### API Routes Used

* `POST /api/session`

## `/signup`

Sign Up Page

### API Routes Used

* `POST /api/users`

## `/home`

Authentication required to access

Navigation bar, upcoming booking list, update upcoming bookings, list of previous bookings, review previous bookings, featured listings, booking search form, user profile button, logout button

### API Routes Used

* `GET /api/users/:id`
* `GET /api/bookings`
* `GET /api/bookings/:id`
* `PUT /api/bookings/:id`
* `DELETE /api/bookings/:id`
* `GET /api/listings`
* `GET /api/listings/:id`
* `POST /api/listings/:id/reviews`
* `PUT /api/listings/:id/reviews`
* `DELETE /api/listings/:id/reviews`
* `DELETE /api/session`

## `/listings/:id`

Authentication required to access

Navigation bar, booking search form, reviews of this listing, book this listing, user profile button, logout button

### API Routes Used

* `GET /api/listings`
* `GET /api/bookings`
* `GET /api/listings/:id`
* `GET /api/listings/:id/reviews`

## `/bookings/`

Authentication required to access

Navigation bar, booking form

### API Routes Used

* `POST /api/listings/:id/bookings`

## `/bookings/:id`

Authentication required to access

Navigation bar, booking form

### API Routes Used

* `PUT /api/bookings/:id`
* `DELETE /api/bookings/:id`
