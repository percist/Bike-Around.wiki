The Bike Around API is organized around REST. This API has predictable resource-oriented URLs, accepts JSON-encoded request bodies, returns JSON-encoded responses, and uses standard HTTP response codes and verbs.

API routes are not user-facing and should only be used by developers.

* [Users](#users)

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

Returns a [user object](#cuser-object) if successful. Returns an error if unsuccessful.

***

# Listings

Endpoints for the `Listings` resource:

* ### [Retrieve All Listings](#retrieve-all-listings) - `GET /api/listings`
* ### [Retrieve a Single Listing](#retrieve-a-single-listing) - `GET /api/listings/:id`
* ### [Book a Listing](#book-a-listing) - `GET /api/bookings/:id`

***
