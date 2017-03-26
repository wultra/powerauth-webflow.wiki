PowerAuth 2.0 Web Auth Server uses Web Sockets for communication between the user interface and the Web Auth backend. This chapter describes the communication protocol.

## Introduction

Web Auth server uses Web Sockets for two-way communication between UI frontend and backend. The UI usually sends user input and the backend sends back responses or asynchronous requests to the UI to do actions such as showing different messages or performing redirects. Web Sockets are used to provide better responsiveness over polling, when available. All messages use the JSON format.

## Communication Protocol Description

### Registration of new Web Socket client

Each web socket client needs to register to initiate communication with the Web Auth server using WebSockets. The server responds with a sessionId which is used in all future communication with this client until communication is terminated. In case the sessionId is not recognized by either the client or the server, or the state of this session is not active, the message is discarded.

Message from the client:
```json
{
    "action": "REGISTER"
}
```

Message from the server (direct response to client request):
```json
{
    "action": "CONFIRM_REGISTRATION",
    "sessionId": "12345678"
}
```

### Server asks the client to display the login form

Message from the server (initiated when the authentication is required):
```json
{
    "action": "DISPLAY_LOGIN_FORM",
    "sessionId": "12345678",
    "operationId": "40269145-d91f-4579-badd-c57fa1133239",
    "showCaptcha: "false"
}
```
The client displays the login form and waits for user input.

### User fills in the login form and clicks "Log In"

Message from the client:
```json
{
    "action": "LOGIN",
    "sessionId": "12345678",
    "operationId": "40269145-d91f-4579-badd-c57fa1133239",
    "method": "BASE64",
    "credentials": "dXNlcm5hbWU6cGFzc3dvcmQ=",
    "captcha": "179421"
}
```

The credentials value is a string - a username and password separated by colon (same format as in HTTP Basic authentication). This value is base64encoded to ensure special characters are transferred properly via web sockets. Captcha value is sent only when it was requested by the server.

### User cancels the login form

Message from the client:
```json
{
    "action": "LOGIN_CANCELED",
    "sessionId": "12345678",
    "operationId": "40269145-d91f-4579-badd-c57fa1133239"
}
```

The server handles the canceled login state.

### Server asks the client to display the payment information form

Message from the server (initiated when the payment is initialized):
```json
{
    "action": "DISPLAY_PAYMENT_INFO",
    "sessionId": "12345678",
    "operationId": "40269145-d91f-4579-badd-c57fa1133239",
    "amount": "100",
    "currency": "CZK"
}
```
The client displays the payment details and waits for user to confirm the payment.

### User confirms the payment

Message from the client:
```json
{
    "action": "PAYMENT_CONFIRM",
    "sessionId": "12345678",
    "operationId": "40269145-d91f-4579-badd-c57fa1133239",
}
```

The server processes the payment confirmation.

### User cancels the payment

Message from the client:
```json
{
    "action": "PAYMENT_CANCEL",
    "sessionId": "12345678",
    "operationId": "40269145-d91f-4579-badd-c57fa1133239"
}
```

The server processes the payment cancelation.

### Server asks the client to display the payment authorization form

Message from the server (initiated when the payment authorization is required):
```json
{
    "action": "DISPLAY_PAYMENT_AUTHORIZATION_FROM",
    "sessionid": "12345678",
    "operationId": "40269145-d91f-4579-badd-c57fa1133239"
}
```
The client displays the payment authorization form and waits for user input.

### User fills in the payment authorization form and clicks "Authorize"

Message from the client:
```json
{
    "action": "AUTHORIZE_PAYMENT",
    "sessionId": "12345678",
    "operationId": "40269145-d91f-4579-badd-c57fa1133239",
    "authorizationCode": "54873215"
}
```

The server processes the authorization message from the client.

### User cancels the payment authorization

Message from the client:
```json
{
    "action": "CANCEL_PAYMENT_AUTHORIZATION",
    "sessionId": "12345678",
    "operationId": "40269145-d91f-4579-badd-c57fa1133239"
}
```

The server processes the cancel authorization message from the client.

### Server asks the client to show a message

Message from the server (initiated when a message needs to be displayed to the user). This message is used to display both information and error messages to the client.

```json
{
    "action": "SHOW_MESSAGE",
    "sessionId": "12345678",
    "messageType": "information",
    "message": "Payment was authorized, redirecting..."
}
```

Similarly for error messages the server would send following message:
```json
{
    "action": "SHOW_MESSAGE",
    "sessionId": "12345678",
    "messageType": "error",
    "message": "Transaction was rejected."
}
```

### Server asks the client to close the communication channel
This message is sent to terminate the communication without a redirect (the last message remains displayed, usually an error in this case).

```json
{
    "action": "CLOSE",
    "sessionId": "12345678"
}
```

### Server asks the client to close the communication channel and proceed with a redirect
This message is sent to terminate the communication with a redirect to an external URL.

```json
{
    "action": "CLOSE_REDIRECT",
    "sessionId": "12345678",
    "redirectUrl": "https://...",
    "delay": 5
}
```
The delay parameter specifies how many seconds to wait before performing the redirect (unless user clicks the redirect link).
