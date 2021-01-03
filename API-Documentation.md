The Bike Around API is organized around REST. This API has predictable resource-oriented URLs, accepts JSON-encoded request bodies, returns JSON-encoded responses, and uses standard HTTP response codes and verbs.

API routes are not user-facing and should only be used by developers.

* [Users](#users)
* [Listings](#listings)
* [Bookings](#bookings)

***

# Users

Endpoints for the `Users` resource:

* ### [Sign Up](#sign-up) - `POST /api/users`
* ### [Log In](#log-in) - `POST /api/session`
* ### [Log Out](#log-out) - `DELETE /api/session`

***

## Sign Up

Creates a new user

`POST /api/users`

**Body Parameters**

| Parameter      | Type   | Description               | Notes |
|:---------------|:------:|:-------------------------:|:------:|
| `username`   | `string` | desired `username`  of the new user  | required |    
| `email`   | `string` | desired `email`  of the new user  | required, unique | 
| `firstName`   | `string` | `firstName`  of the new user  | required |    
| `lastName`   | `string` | `lastName`  of the new user  | required |    
| `zip`   | `integer` | `zip`  of the new user  | required |    
| `password`   | `string` | `password`  of the new user  | required |    
| `confirmPassword`   | `string` | `password` of the new user| required, same as `password` |    

**Returns**

Returns a [current user object](#current-user-object) if successful and sets an HTTP-only auth cookie. Returns an error if unsuccessful.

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

## Log Out

Logs out the current user, requires authentication with cookie

`DELETE /api/session`

**Returns**

Returns a success message successful and removes an HTTP-only auth cookie. Returns an error if unsuccessful.

***

## Validates a user.

Validates the current user is the validated user.

`GET /api/session`

**Returns**

Returns a user object if successful. Returns an empty response if unsuccessful.

***

# Listings

Endpoints for the `Listings` resource:

* ### [Retrieve All Listings](#retrieve-all-listings) - `GET /api/listings`
* ### [Retrieve a Single Listing](#retrieve-a-single-listing) - `GET /api/listings/:id`

***

## Retrieve All Listings

Retrieves all listings

`GET /api/listings`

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

# Bookings

Endpoints for the `Bookings` resource:

* ### [Retrieve All Bookings](#retrieve-all-bookings) - `GET /api/bookings`
* ### [Retrieve a Single Booking](#retrieve-a-single-booking) - `GET /api/bookings/:id`
* ### [Create a Booking](#create-a-booking) - `POST /api/listings/:id/bookings`
* ### [Edit a Booking](#edit-a-booking) - `PUT /api/bookings/:id`
* ### [Confirm a Booking](#confirm-a-booking) - 'PUT /api/bookings/:id/confirm'
* ### [Delete a Booking](#delete-a-booking) - `Patch /api/bookings/:id'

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
| `id`           | `ID`   | `id` of the listing to book    | required |    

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

## Confirm a Booking

`PUT /api/bookings/:id/confirm`

**Path Parameters**

| Parameter      | Type   | Description                    | Notes    |
|:---------------|:------:|:------------------------------:|:--------:|
| `id`           | `ID`   | `id` of the booking to edit    | required |    

**Returns**

Returns a [booking object](#booking-object) if successful. Returns an error if unsuccessful.

***


## Delete a Booking

`PATCH /api/bookings/:id`

**Path Parameters**

| Parameter      | Type   | Description                    | Notes    |
|:---------------|:------:|:------------------------------:|:--------:|
| `id`           | `ID`   | `id` of the booking to edit    | required |    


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
      "url": https://s14761.pcdn.co/wp-content/uploads/sites/3/2019/07/Trek-Domane-SLR-Project-One-MY-2020-Endurance-All-Road-Bike-Rennrad-Test-Review-061-980x653.jpg"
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