PowerAuth 2.0 Web Auth Server communicates with the Credentials Server via a RESTful API to handle authentication. This chapter defines the RESTful API implemented by Credentials Server and consumed by the Web Auth Server during authentication.

There are two modes of operation:
* **TEST** - authentication requests are sent in test mode and real authentication is not performed (predefined list of usernames and passwords is used for testing), this mode is used for testing during development
* **PROD** - authentication requests are sent in production mode and real authentication against a credential store is performed, this mode is used for real deployment

## Error handling

PowerAuth 2.0 compliant Credentials Server uses a unified format for error response body, accompanied with an appropriate HTTP status code. Besides the HTTP error codes that application server may return regardless of server application (such as 404 when resource is not found or 503 when server is down), following status codes may be returned:

| Code | Description |
|------|-------------|
| 200  | OK response, no issues |
| 400  | Issue with a request format, or issue of the business logic |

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
    "authenticate": {        
        "username": "userxyz",
        "password": "secret",
        "authMethod": "BASIC",
        "requestType": "TEST"
    }
}
```

* The only currently supported authentication method is BASIC, however this field is present for future extensions of the API.
* The requestType values are either "TEST" or "PROD", as explained in the introduction text.

### Response - authentication succeeded

- Status Code: `200`
- Headers:
	- `Content-Type: application/json`

```json
{
    "status": "AUTH_SUCCESS",
    "userId": "12345678"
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

### Response - username is missing or empty

- Status Code: `400`
- Headers:
	- `Content-Type: application/json`

```json
{
    "status": "ERROR",
    "responseObject": {
        "code": "USERNAME_MISSING",
        "message": "Invalid request: username is missing"
    }
}
```

### Response - password is missing or empty

- Status Code: `400`
- Headers:
	- `Content-Type: application/json`

```json
{
    "status": "ERROR",
    "responseObject": {
        "code": "PASSWORD_MISSING",
        "message": "Invalid request: password is missing"
    }
}
```

### Response - authMethod is missing or empty

- Status Code: `400`
- Headers:
	- `Content-Type: application/json`

```json
{
    "status": "ERROR",
    "responseObject": {
        "code": "AUTH_METHOD_MISSING",
        "message": "Invalid request: authMethod is missing"
    }
}
```

### Response - requestType is missing or empty

- Status Code: `400`
- Headers:
	- `Content-Type: application/json`

```json
{
    "status": "ERROR",
    "responseObject": {
        "code": "REQUEST_TYPE_MISSING",
        "message": "Invalid request: requestType is missing"
    }
}
```

### Response - username format is invalid

This error should be return when username format is invalid - either it contains unsupported characters or it is too long.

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

This error should be return when password format is invalid - either it contains unsupported characters or it is too long.

- Status Code: `400`
- Headers:
	- `Content-Type: application/json`

```json
{
    "status": "ERROR",
    "responseObject": {
        "code": "PASSWORD_FORMAT_INVALID",
        "message": "Invalid request: username format is invalid"
    }
}
```

### Response - unsupported authentication method (currently only BASIC method is supported)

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


### Response - requestType is invalid (does not contain 'TEST' or 'PROD')

- Status Code: `400`
- Headers:
	- `Content-Type: application/json`

```json
{
    "status": "ERROR",
    "responseObject": {
        "code": "REQUEST_TYPE_INVALID",
        "message": "Invalid request: requestType is invalid"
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
        "code": INTERNAL_ERRROR",
        "message": "Exception occurred at ..."
    }
}
```
