# User-facing routes

## `/`

###Splash Page

Authentication not required to access

### API Routes Used

* `POST /api/session`
* `POST /api/users`

Navigation bar, login button, sign up button, demo button, see all listings button

***

## `/listings`

### Listings Gallery Page

Authentication not required to access

### API Routes Used

* `GET /api/users/:id`
* `GET /api/listings`

Navigatino bar, search bar, listing cards, listing gallery

***

## `/listings/:id`

### Listing Page

Authentication not required to access

Navigation bar, booking search form

### API Routes Used

* `GET /api/listings/:id`
* `POST /api/bookings`

***

## `/listings/:id/bookings/:id`

### Booking Form

Authentication required to access

Navigation Bar, Booking Form, Confirm Booking Button

### API Routes Used

* `GET /api/listings/:id`
* `GET /api/listings/:id/bookings/:id`
* `PUT /api/bookings/:id/confirm`

## `/listings/:id/bookings/:id/edit`

### Booking Page

Authentication required to access

Navigation Bar, Booking Page, Edit Booking, Cancel Booking

* `GET /api/listings/:id/bookings:id`
* `PATCH /api/bookings/:id`
* `PUT /api/bookings/:id`

## `/bookings`

### Bookings Gallery

Authentication required to access

Navigation bar, bookings gallery

### API Routes Used

* `GET /api/bookings`
* `GET /api/listings/:id`