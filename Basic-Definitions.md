This chapter describes basic definitions of terminology used during the Web Flow authentication and authorization process.

The terminology described below is used widely in documentation, Web Flow database model and Web Flow source code. Understanding of most of these terms is required when deploying Web Flow.

## General Terminology

### Authentication

Authentication is the process of verifying the identity of a user. 

Web Flow authentication step identifies the user and stores the user identity.

_A typical example of authentication is signing in using a login form with username and password._

### Authorization

Authorization is the process of verifying permission granted by an authority.

Web Flow authorization step verifies that the user grants a permission to perform an operation.

_A typical example of authorization is verifying that user grants a permission to process a payment using PIN code/fingerprint/SMS code on a mobile device owned by the user._

### Federated authentication and authorization

Federated authentication and authorization allows user to become authenticated and authorize the operation in one system while accessing another system.

_Web Flow is used for authentication and authorization in order to secure another otherwise unprotected system._

### Authentication and authorization process

Authentication and authorization process in Web Flow is a process which includes one or more authentication steps. Given the security requirements of the operation different authentication and/or authorization steps are required.

_Example of a single step process (login):_
- _Authorization of user identity using a login form with username and password._

_Example of a process with multiple steps (payment authorization):_
- _Authorization of user identity using a login form with username and password._
- _Review of payment details by the user with choice of next authorization step._
- _(option 1) Authorization of payment using SMS message with one time password (OTP) rewritten to a web form._
- _(option 2) Authorization of payment using fingerprint in application running on user mobile device (online mobile token authorization)._
- _(option 3) Authorization of payment using QR code with offline signature rewritten to a web form (offline mobile token authorization)._

In the example above, the authentication and authorization process is completed once all required steps succeed.  In case any of the steps fails, the whole process fails and operation is not authorized.

## Web Flow Terminology
* Operation
* Operation ID
* Operation name
* Operation type
* Operation status
* Operation step
* Operation data
* Operation form data
* Operation field attribute
* Operation history
* Operation list
* Operation review
* Operation detail
* Authentication method
* Authentication method choice
* Next step of an operation
* Next step definition
* Next step user preferences
* Authentication step result
* Authorization failure count
* Maximum authorization failure count
* HTTP session
* Web Flow session
* Web socket session
* Resource localization
* Resource translation
* User ID

## Authentication steps
* User ID assignment
* Form based authentication
* Operation review
* SMS OTP authorization
* Mobile token authorization

## PowerAuth Terminology
* Application
* Application version
* Activation
* Push message registration
* Push message delivery
* Signature verification
* Token verification
* Online mobile token verification
* Offline mobile token verification

## OAuth 2.0 Terminology
* OAuth 2.0 provider
* OAuth 2.0 client
* OAuth 2.0 access token
* OAuth 2.0 refresh token
* OAuth 2.0 code
* OAuth 2.0 authentication server
* OAuth 2.0 resource server
