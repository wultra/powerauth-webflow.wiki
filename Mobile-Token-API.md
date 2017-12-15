List of error codes in Mobile Token API:

### PUSH_REGISTRATION_FAILED 
HTTP status code: 500 - INTERNAL SERVER ERRROR

Description: Failed registration to push server, this error can be ignored, mtoken works without push messages, too

Endpoints:
  * /api/push/device/register/signature
  * /api/push/device/register/token

### INVALID_REQUEST 
HTTP status code: 400 - BAD_REQUEST

Description: invalid request sent - missing request object in request

Endpoints:
  * /api/auth/token/app/operation/authorize
  * /api/push/device/register/signature
  * /api/push/device/register/token

### INVALID_ACTIVATION
HTTP status code: 400 - BAD_REQUEST

Description: activation is not valid (it is different from configured activation)

Endpoints:
  * /api/auth/token/app/operation/list/signature
  * /api/auth/token/app/operation/list

### POWERAUTH_AUTH_FAIL
HTTP status code: 401 - UNAUTHORIZED

Description: PowerAuth authentication failed

Endpoints:
  * /api/auth/token/app/operation/list
  * /api/auth/token/app/operation/authorize
  * /api/auth/token/app/operation/cancel
  * /api/push/device/register/signature
  * /api/push/device/register/token

### OPERATION_ALREADY_FINISHED 
HTTP status code: 400 - BAD_REQUEST

Description: operation is already finished

Endpoints:
  * /api/auth/token/app/operation/authorize

### OPERATION_ALREADY_FAILED
HTTP status code: 400 - BAD_REQUEST

Description: operation is already failed

Endpoints:
  * /api/auth/token/app/operation/authorize

### OPERATION_EXPIRED 
HTTP status code: 400 - BAD_REQUEST

Description: operation is expired

Endpoints:
  * /api/auth/token/app/operation/authorize
