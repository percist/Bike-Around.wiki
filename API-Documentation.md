The Bike Around API is organized around REST. This API has predictable resource-oriented URLs, accepts JSON-encoded request bodies, returns JSON-encoded responses, and uses standard HTTP response codes and verbs.

API routes are not user-facing and should only be used by developers.

* [Users](#users)
* [Listings](#listings)
* [Reviews](#reviews)
* [Bookings](#bookings)

***

# Users

Endpoints for the `Users` resource:

* ### [Log In](#log-in) - `POST /api/session`
* ### [Sign Up](#sign-up) - `POST /api/users`
* ### [Log Out](#log-out) - `DELETE /api/session`
* ### [Retrieve Single User](#retrieve-single-user) - `GET /api/users/:id`

***

## Log in

Logs in an existing user

`POST /api/session`

**Body Parameters**

| Parameter      | Type   | Description               | Notes |
|:---------------|:------:|:-------------------------:|:------:|
| `credential`   | `string` | `username` or `email` of the user logging in | required |    
| `password`   | `string` | `password` of the user logging in | required |    

**Returns**

Returns a [current user object](#current-user-object) if successful and sets an HTTP-only auth cookie. Returns an error if unsuccessful.

***


## Sign Up

Creates a new user

`POST /api/users`

**Body Parameters**

| Parameter      | Type   | Description               | Notes |
|:---------------|:------:|:-------------------------:|:------:|
| `username`   | `string` | desired `username`  of the new user  | required |    
| `email`   | `string` | desired `email`  of the new user  | required, unique | 
| `phoneNumber`   | `string` | `phoneNumber`  of the new user  | required |    
| `firstName`   | `string` | `firstName`  of the new user  | required |    
| `lastName`   | `string` | `lastName`  of the new user  | required |    
| `address1`   | `string` | `address1`  of the new user  | required |    
| `address2`   | `string` | `address2`  of the new user  | optional |    
| `city`   | `string` | `city`  of the new user  | required |    
| `state`   | `string` | `state`  of the new user  | required |    
| `zip`   | `integer` | `zip`  of the new user  | required |    
| `password`   | `string` | `password`  of the new user  | required |    
| `confirmPassword`   | `string` | `password` of the new user| required, same as `password` |    

**Returns**

Returns a [current user object](#current-user-object) if successful and sets an HTTP-only auth cookie. Returns an error if unsuccessful.

***

## Log Out

Logs out the current user, requires authentication with cookie

`DELETE /api/session`

**Returns**

Returns a success message successful and removes an HTTP-only auth cookie. Returns an error if unsuccessful.

***

## Retrieve Single User

`GET /api/users/:id`

**Path Parameters**

| Parameter      | Type   | Description               | Notes |
|:---------------|:------:|:-------------------------:|:------:|
| `id`   | `ID` | `id` of the user | required |    

**Returns**

Returns a [user object](#user-object) if successful. Returns an error if unsuccessful.

***

# Listings

Endpoints for the `Listings` resource:

* ### [Retrieve All Listings](#retrieve-all-listings) - `GET /api/listings`
* ### [Retrieve a Single Listing](#retrieve-a-single-listing) - `GET /api/listings/:id`
* ### [Book a Listing](#book-a-listing) - `GET /api/bookings/:id`

***

## Retrieve All Listings

Retrieves all listings

`GET /api/listings`

**Query Parameters**

| Parameter      | Type   | Description               | Notes |
|:---------------|:------:|:-------------------------:|:------:|
| `limit`   | `integer` | `limit` of how many listings can be retrieved at one time | optional, default of 20, max of 100|    
| `location`   | `string` | `location` of listings | optional|   

TODO - additional query parameters

**Returns**

Returns an array of [listing objects](#listing-object) if successful. Returns an error if unsuccessful.

***

## Retrieve Single Listing

`GET /api/listings/:id`

**Path Parameters**

| Parameter      | Type   | Description               | Notes |
|:---------------|:------:|:-------------------------:|:------:|
| `id`   | `ID` | `id` of the listing to retrieve| required |    

**Returns**

Returns a [listing object](#listing-object) if successful. Returns an error if unsuccessful.

***

# Reviews

Endpoints for the `Reviews` resource:

* ### [Create a Review](#create-a-review) - `POST /api/listings/:id/reviews`
* ### [Edit a Review](#edit-a-review) - `PUT /api/listings/:id/reviews`
* ### [Delete a Review](#delete-a-review) - `DELETE /api/listings/:id/reviews`

***

## Create a Review

`POST /api/listings/:id/reviews`

**Path Parameters**

| Parameter      | Type   | Description               | Notes |
|:---------------|:------:|:-------------------------:|:------:|
| `id`   | `ID` | `id` of the listing to review| required |    

**Returns**

Returns the listing reviewed as a [listing object](#listing-object) if successful. Returns an error if unsuccessful.

***

## Edit a Review

`PUT /api/listings/:id/reviews`

**Path Parameters**

| Parameter      | Type   | Description               | Notes |
|:---------------|:------:|:-------------------------:|:------:|
| `id`   | `ID` | `id` of the listing to review| required |    

**Returns**

Returns the listing reviewed as a [listing object](#listing-object) if successful. Returns an error if unsuccessful.

***

## Delete a Review

`DELETE /api/listings/:id/reviews`

**Returns**

Returns a success message successful and removes an HTTP-only auth cookie. Returns an error if unsuccessful.

***

# Bookings

Endpoints for the `Bookings` resource:

* ### [Retrieve All Bookings](#retrieve-all-bookings) - `GET /api/bookings`
* ### [Retrieve a Single Booking](#retrieve-a-single-booking) - `GET /api/bookings/:id`
* ### [Create a Booking](#create-a-booking) - `POST /api/listings/:id/bookings`
* ### [Edit a Booking](#edit-a-booking) - `PUT /api/bookings/:id`
* ### [Delete a Booking](#delete-a-booking) - `DELETE /api/bookings/:id

***

## Retrieve All Bookings

Retrieves all bookings

`GET /api/bookings`  

**Returns**

Returns an array of [booking objects](#booking-object) if successful. Returns an error if unsuccessful.

***

## Retrieve a Single Booking

`GET /api/bookings/:id`

**Path Parameters**

| Parameter      | Type   | Description                    | Notes    |
|:---------------|:------:|:------------------------------:|:--------:|
| `id`           | `ID`   | `id` of the booking to retrieve| required |    

**Returns**

Returns a [booking object](#booking-object) if successful. Returns an error if unsuccessful.

***

## Create a Booking

`POST /api/listings/:id/bookings`

**Path Parameters**

| Parameter      | Type   | Description                    | Notes    |
|:---------------|:------:|:------------------------------:|:--------:|
| `id`           | `ID`   | `id` of the listing to book| required |    

**Returns**

Returns a [booking object](#booking-object) if successful. Returns an error if unsuccessful.

***

## Edit a Booking

`PUT /api/bookings/:id`

**Path Parameters**

| Parameter      | Type   | Description                    | Notes    |
|:---------------|:------:|:------------------------------:|:--------:|
| `id`           | `ID`   | `id` of the booking to edit    | required |    

**Returns**

Returns a [booking object](#booking-object) if successful. Returns an error if unsuccessful.

***

## Delete a Booking

`DELETE /api/bookings/:id`

**Returns**

Returns a success message if successful. Returns an error if unsuccessful.

***

---

## Objects

### Current User Object

```json
{
  "id": 1,
  "username": "zagreus",
  "email": "zagreus@bluebird.com"
}
```

### User Object

```json
{
  "id": 1,
  "username": "zagreus"
}
```

### Success Message

```json
{
  "message": "success"
}
```

### Listing Object

```json
{
  "id": 41,
  "brand": "Trek",
  "model": "Fuel EX",
  "createdAt": "2020-10-18T20:26:34.256Z",
  "updatedAt": "2020-10-18T20:26:34.256Z",
  "pricePerDay": 5000,
  "pricePerWeek": 15000,
  "isAvailable": true,
  "latitude": 51.505,
  "longitude": -0.09,
  "type": {
    "id": 1,
    "name": "Mountain",
  },
  "size": {
    "id": 6,
    "name": "Medium",
  },
  "listingBikePicture": [
    {
      "PictureId": 1,
    },
    {
      "PictureId": 3,
    }
  ],
  "reviews": [
    {
      "ratingId": 1,
      "userId": 4,
      "review": "Great bike with lots of upgrades!",
      "stars": 10,
    },
    {
      "ratingId": 2,
      "userId": 5,
      "review": "A little outdated but in great shape.",
      "stars": 6,
    }
  ]
}
```

### Booking Object

```json
{
  "id": 844,
  "listingId": 3,
  "startDay": "2020-10-18",
  "endDay": "2020-10-19",
  "status": "pending",
  "duration": 2,
  "createdAt": "2020-10-18T20:26:34.256Z",
  "updatedAt": "2020-10-18T20:26:34.256Z",
```