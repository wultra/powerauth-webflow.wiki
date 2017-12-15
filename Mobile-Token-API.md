List of error codes in Mobile Token API:

### PUSH_REGISTRATION_FAILED 
HTTP status code: 500 - INTERNAL SERVER ERRROR

Description: Failed registration to push server, this error can be ignored, mtoken works without push messages, too

Endpoints:
  * /device/register/signature
  * /device/register/token

### INVALID_REQUEST 
HTTP status code: 400 - BAD_REQUEST

Description: invalid request sent - missing request object in request

Endpoints:
  * /operation/authorize
  * /device/register/signature
  * /device/register/token

### INVALID_ACTIVATION
HTTP status code: 400 - BAD_REQUEST

Description: activation is not valid (it is different from configured activation)

Endpoints:
  * /operation/list/signature
  * /operation/list

### POWERAUTH_AUTH_FAIL
HTTP status code: 401 - UNAUTHORIZED

Description: PowerAuth authentication failed

Endpoints:
  * /operation/list
  * /operation/authorize
  * /operation/cancel
  * /device/register/signature
  * /device/register/token

### OPERATION_ALREADY_FINISHED 
HTTP status code: 400 - BAD_REQUEST

Description: operation is already finished

Endpoints:
  * /operation/authorize

### OPERATION_ALREADY_FAILED
HTTP status code: 400 - BAD_REQUEST

Description: operation is already failed

Endpoints:
  * /operation/authorize

### OPERATION_EXPIRED 
HTTP status code: 400 - BAD_REQUEST

Description: operation is expired

Endpoints:
  * /operation/authorize
