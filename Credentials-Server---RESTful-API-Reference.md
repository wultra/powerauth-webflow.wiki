PowerAuth 2.0 Web Auth Server communicates with the Credentials Server via a RESTful API to handle authentication. This chapter defines the RESTful API implemented by Credentials Server and consumed by the Web Auth Server during authentication.

## Status codes and error handling

PowerAuth 2.0 compliant Credentials Server uses a unified format for error response body, accompanied with an appropriate HTTP status code. Besides the HTTP error codes that application server may return regardless of server application (such as 404 when resource is not found or 503 when server is down).

The list of expected status codes during authentication:

| Code | Description |
|------|-------------|
| 200  | OK response, user was authenticated |
| 400  | Bad request - username and/or password is missing or has invalid format |
| 401  | Authentication failed - you can provide reason in the message in case it is available |

All error responses that are produced by the Credentials Server should have following body:

```json
{
    "status": "ERROR",
    "responseObject": {
        "code": "ERROR_CODE",
        "message": "ERROR_MESSAGE_IN_ENGLISH"
    }
}
```

Expected error messages are explained in details in the following text below.

## Authentication

Performs an authentication operation.

<table>
	<tr>
		<td>Method</td>
		<td><code>POST</code></td>
	</tr>
	<tr>
		<td>Resource URI</td>
		<td><code>/authenticate</code></td>
	</tr>
</table>

### Request

- Headers:
	- `Content-Type: application/json`

```json
{
    "requestObject": {
        "username": "userxyz",
        "password": "s3cret",
        "type": "BASIC"
    }
}
```

* The only currently supported authentication method is BASIC, however this field is present for future extensions of the API.

### Response - authentication succeeded

- Status Code: `200`
- Headers:
	- `Content-Type: application/json`

```json
{
    "status": "SUCCESS",
    "responseObject": {
        "userId": "12345678"
    }
}
```

The userId value is a system-wide unique identifier identifying the user who was just authenticated.

### Response - authentication failed

This message should be sent when the Credentials server receives a correct message, however the username and password combination is invalid.

- Status Code: `401`
- Headers:
	- `Content-Type: application/json`

```json
{
    "status": "ERROR",
    "responseObject": {
        "code": "AUTH_FAIL",
        "message": "User authentication failed"
    }
}
```

When the authentication fails because of another reason, such as too many attempts to authenticate for given username, return:

```json
{
    "status": "ERROR",
    "responseObject": {
        "code": "AUTH_FAIL",
        "message": "User authentication failed, reason: maximum number of attempts exceeded for given username"
    }
}
```


### Response - username format is invalid

This error should be return when username format is invalid - either it contains unsupported characters or it is empty or too long.

- Status Code: `400`
- Headers:
	- `Content-Type: application/json`

```json
{
    "status": "ERROR",
    "responseObject": {
        "code": "USERNAME_FORMAT_INVALID",
        "message": "Invalid request: username format is invalid"
    }
}
```

### Response - password format is invalid

This error should be return when password format is invalid - either it contains unsupported characters or it is empty or too long.

- Status Code: `400`
- Headers:
	- `Content-Type: application/json`

```json
{
    "status": "ERROR",
    "responseObject": {
        "code": "PASSWORD_FORMAT_INVALID",
        "message": "Invalid request: password format is invalid"
    }
}
```

### Response - unsupported authentication type (currently only BASIC type is supported)

- Status Code: `400`
- Headers:
	- `Content-Type: application/json`

```json
{
    "status": "ERROR",
    "responseObject": {
        "code": "AUTH_METHOD_UNSUPPORTED",
        "message": "Invalid request: method is not supported"
    }
}
```

### Response - internal error

This error should be used for all unexpected errors.

- Status Code: `500`
- Headers:
	- `Content-Type: application/json`

```json
{
    "status": "ERROR",
    "responseObject": {
        "code": "INTERNAL_SERVER_ERROR",
        "message": "Exception occurred at ..."
    }
}
```
