The Bike Around API is organized based on REST. The API has predictable resource-oriented URLs, accepts JSON-encoded request bodies, returns JSON-encoded responses, and uses standard HTTP response codes and verbs.

## Users

### Log In 
Logs in an existing user
 
#### `POST /api/session`

#### Body Parameters

| Parameter    | Type     | Description                                  | Notes    |
| :----------- | :------- | :------------------------------------------- | :------- |
| `credential` | `string` | `username` or `email` of the user logging in | required |
| `password`   | `string` | `password` of the user logging in            | required |

#### Returns

Returns a [current user object(#current-user-object) if successful and sets an HTTP-only auth cookie. Returns an error otherwise.

***