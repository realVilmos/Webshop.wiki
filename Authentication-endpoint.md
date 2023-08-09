---
date: 2023-08-09
---

# Register {#_register}

Request:

``` http
POST /api/auth/register HTTP/1.1
Content-Type: application/json
Content-Length: 93
Host: localhost:8080

{"firstname":"John","lastname":"Doe","email":"john.doe@example.com","password":"password123"}
```

Response:

``` http
HTTP/1.1 200 OK
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
```

An email will be sent to the user's email address with a verification
link. The user can authenticate once registered.

## Trying to register using an already used email {#_trying_to_register_using_an_already_used_email}

Response:

``` http
HTTP/1.1 409 Conflict
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
```

# Authentication {#_authentication}

Request:

``` http
POST /api/auth/authenticate HTTP/1.1
Content-Type: application/json
Content-Length: 48
Host: localhost:8080

{"email":"test@email.com","password":"password"}
```

Response:

``` http
HTTP/1.1 200 OK
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Content-Type: application/json
Content-Length: 163

{"user_id":1,"email":"john.doe@example.com","first_name":"John","last_name":"Doe","role":"USER","access_token":"an_access_token","refresh_token":"a_refresh_token"}
```

+----------------------+----------------------+-----------------------+
| Path                 | Type                 | Description           |
+======================+======================+=======================+
| `user_id`            | `Number`             | User ID               |
+----------------------+----------------------+-----------------------+
| `email`              | `String`             | User's email          |
+----------------------+----------------------+-----------------------+
| `role`               | `String`             | User's role           |
+----------------------+----------------------+-----------------------+
| `first_name`         | `String`             | User's first name     |
+----------------------+----------------------+-----------------------+
| `last_name`          | `String`             | User's last name      |
+----------------------+----------------------+-----------------------+
| `access_token`       | `String`             | New access token      |
+----------------------+----------------------+-----------------------+
| `refresh_token`      | `String`             | New refresh token     |
+----------------------+----------------------+-----------------------+

## Trying to login with invalid credentials {#_trying_to_login_with_invalid_credentials}

Note that at the moment, this error will be thrown aswell if the user is
not registered. Response:

``` http
HTTP/1.1 401 Unauthorized
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Content-Type: text/plain;charset=UTF-8
Content-Length: 24

Invalid user credentials
```

# Refreshing tokens {#_refreshing_tokens}

When an access token gets invalid, this endpoint can be called to get
new access and refresh tokens.

Request:

``` http
GET /api/auth/refresh-token HTTP/1.1
Content-Type: application/json
Authorization: Bearer <old_refresh_token>
Host: localhost:8080
```

Response:

``` http
HTTP/1.1 200 OK
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Content-Type: application/json
Content-Length: 174

{"user_id":1,"email":"john.doe@example.com","first_name":"John","last_name":"Doe","role":"USER","access_token":"<a_new_access_token>","refresh_token":"<a_new_refresh_token>"}
```

Here we return the user details aswell, for if a change has been done to
any user detail, the user gets the updated details.

+----------------------+----------------------+-----------------------+
| Path                 | Type                 | Description           |
+======================+======================+=======================+
| `user_id`            | `Number`             | User ID               |
+----------------------+----------------------+-----------------------+
| `email`              | `String`             | User's email          |
+----------------------+----------------------+-----------------------+
| `role`               | `String`             | User's role           |
+----------------------+----------------------+-----------------------+
| `first_name`         | `String`             | User's first name     |
+----------------------+----------------------+-----------------------+
| `last_name`          | `String`             | User's last name      |
+----------------------+----------------------+-----------------------+
| `access_token`       | `String`             | New access token      |
+----------------------+----------------------+-----------------------+
| `refresh_token`      | `String`             | New refresh token     |
+----------------------+----------------------+-----------------------+

If a multiple requests comes to refresh in the same millisecond, to
avoid producing the exact same tokens, this response comes:

``` http
HTTP/1.1 401 Unauthorized
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Content-Type: text/plain;charset=UTF-8
Content-Length: 46

Another refresh request is already in progress
```

If a request comes without a bearer or invalid JWT token:

``` http
HTTP/1.1 401 Unauthorized
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Content-Type: text/plain;charset=UTF-8
Content-Length: 32

Invalid or missing refresh token
```

If the token is valid, but the extracted used is not found (can be
caused by complitely removing a user from the database and the user
tries to access the refresh:

``` http
HTTP/1.1 401 Unauthorized
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Content-Type: text/plain;charset=UTF-8
Content-Length: 14

User not found
```

# Verification {#_verification}

This endpoint will be called to verify the email address. A link with an
URL containing the code is sent to the user, and upon visiting the link
with this code, the user activates their account and confirming their
email address.

Request:

``` http
GET /api/auth/verify?code=someCode HTTP/1.1
Host: localhost:8080
```

Response:

``` http
HTTP/1.1 200 OK
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Content-Type: text/plain;charset=UTF-8
Content-Length: 29

{"message": "verify_success"}
```

If the code is already activated, or doesn't exist:

``` http
HTTP/1.1 400 Bad Request
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Content-Type: text/plain;charset=UTF-8
Content-Length: 26

{"message": "verify_fail"}
```
