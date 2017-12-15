List of error codes in Mobile Token API:

* PUSH_REGISTRATION_FAILED (500) - failed registration to push server, this error can be ignored, mtoken works without push messages, too

Endpoints:
  * /device/register/signature
  * /device/register/token

* INVALID_REQUEST (400) - invalid request sent - missing request object in request
Endpoints:
  * /operation/authorize
  * /device/register/signature
  * /device/register/token

* INVALID_ACTIVATION (400) - activation is not valid (it is different from configured activation)

Endpoints:
  * /operation/list/signature
  * /operation/list

* POWERAUTH_AUTH_FAIL (401) - PowerAuth authentication failed

Endpoints:
  * /operation/list
  * /operation/authorize
  * /operation/cancel
  * /device/register/signature
  * /device/register/token

* OPERATION_ALREADY_FINISHED (400) - operation is already finished

Endpoints:
  * /operation/authorize

* OPERATION_ALREADY_FAILED (400) - operation is already failed

Endpoints:
  * /operation/authorize

* OPERATION_EXPIRED (400) - operation is expired

Endpoints:
  * /operation/authorize
