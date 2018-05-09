---
layout: page
title: NextStep Server RESTful API Reference
---

PowerAuth Web Flow communicates with the Next Step Server via a REST API to resolve the next step in the authentication process. This chapter defines the REST API implemented by Next Step Server and consumed by the Web Flow Server during authentication. The REST API can be also used by other components.

The Next Step API can list available authentication methods and enable/disable authentication methods per user. Authentication method configuration can be updated - for instance the activation ID of registered user device is set for the Mobile Token authentication method.

The Next Step API is also used by other components involved in the authentication process (e.g. Mobile Token which uses the API indirectly through Web Flow or a party initiating a new operation). The API can be used to query operation details, create an operation, update an operation (move it to the next step) as well as update operation form data and set chosen authentication method as the user progresses in the authentication and authorization process.

Following topics are covered in this chapter:
- [[Status codes and error handling|Next-Step-Server-REST-API-Reference#status-codes-and-error-handling]]
- [[Service status|Next-Step-Server-REST-API-Reference#service-status]]
- [[Authentication methods|Next-Step-Server-REST-API-Reference#authentication-methods]]
  - [[List authentication methods|Next-Step-Server-REST-API-Reference#list-authentication-methods]]
  - [[List authentication methods enabled for given user|Next-Step-Server-REST-API-Reference#list-authentication-methods-enabled-for-given-user]]
  - [[Enable an authentication method for given user|Next-Step-Server-REST-API-Reference#enable-an-authentication-method-for-given-user]]
  - [[Disable an authentication method for given user|Next-Step-Server-REST-API-Reference#disable-an-authentication-method-for-given-user]]
- [[Operations|Next-Step-Server-REST-API-Reference#operations]]
  - [[Operation form data|Next-Step-Server-REST-API-Reference#operation-formdata]]
  - [[Create an operation|Next-Step-Server-REST-API-Reference#create-an-operation]]
  - [[Update an operation|Next-Step-Server-REST-API-Reference#update-an-operation]]
  - [[Operation detail|Next-Step-Server-REST-API-Reference#operation-detail]]
  - [[List pending operations|Next-Step-Server-REST-API-Reference#list-pending-operations]]
  - [[Update operation form data|Next-Step-Server-REST-API-Reference#update-operation-formdata]]
  - [[Set chosen authentication method|Next-Step-Server-REST-API-Reference#set-chosen-authentication-method]]

You can access the generated REST API documentation in deployed Next Step:

```
http[s]://[host]:[port]/powerauth-nextstep/swagger-ui.html
```

## Status codes and error handling

PowerAuth 2.0 Web Auth Server uses a unified format for error response body, accompanied with an appropriate HTTP status code. Besides the HTTP error codes that application server may return regardless of server application (such as 404 when resource is not found or 503 when server is down).

The list of error status codes:

| Code | Description |
|------|-------------|
| 200  | OK response - REST API call succeeded |
| 500  | Server error - details in the message |

All error responses that are produced by the Next Step Server have following body:

```json
{
    "status": "ERROR",
    "responseObject": {
        "code": "ERROR_CODE",
        "message": "ERROR_MESSAGE_I18N_KEY"
    }
}
```

## Service Status

Get a system status response, with basic information about the running application.

<table>
<tr>
<td>Method</td>
<td><code>GET</code></td>
</tr>
<tr>
<td>Resource URI</td>
<td>/api/service/status</td>
</tr>
</table>

#### **Response**

```json
{
    "status" : "OK",
    "responseObject": {
        "applicationName" : "powerauth-nextstep",
        "applicationDisplayName" : "PowerAuth 2.0 Next Step Server",
        "applicationEnvironment" : "",
        "timestamp" : "2017-03-14T14:54:14Z"
    }  
}
```

- `applicationName` - Application name.
- `applicationDisplayName` - Application display name.
- `applicationEnvironment` - Application environment.
- `timestamp` - Response timestamp.

## Authentication methods

### List authentication methods

Lists all authentication methods supported by the server.

<table>
    <tr>
        <td>Method</td>
        <td><code>POST</code></td>
    </tr>
    <tr>
        <td>Resource URI</td>
        <td><code>/auth-method/list</code></td>
    </tr>
</table>

#### Request

- Headers:
    - `Content-Type: application/json`

```json
{
    "requestObject": {        
    }
}
```

#### Response
- Status Code: `200`
- Headers:
    - `Content-Type: application/json`

```json
{
  "status": "OK",
  "responseObject": {
    "authMethods": [
      {
        "authMethod": "INIT",
        "hasUserInterface": false,
        "displayNameKey": null
      },
      {
        "authMethod": "USER_ID_ASSIGN",
        "hasUserInterface": false,
        "displayNameKey": null
      },
      {
        "authMethod": "USERNAME_PASSWORD_AUTH",
        "hasUserInterface": true,
        "displayNameKey": "method.username_password"
      },
      {
        "authMethod": "POWERAUTH_TOKEN",
        "hasUserInterface": true,
        "displayNameKey": "method.powerauth_token"
      },
      {
        "authMethod": "SHOW_OPERATION_DETAIL",
        "hasUserInterface": true,
        "displayNameKey": "method.show_operation_detail"
      },
      {
        "authMethod": "SMS_KEY",
        "hasUserInterface": true,
        "displayNameKey": "method.sms_key"
      }
    ]
  }
}
```


### List authentication methods enabled for given user

Lists all authentication methods enabled for given user.

<table>
    <tr>
        <td>Method</td>
    <td><code>POST</code></td>
    </tr>
    <tr>
        <td>Resource URI</td>
        <td><code>/user/auth-method/list</code></td>
    </tr>
</table>

#### Request

- Headers:
    - `Content-Type: application/json`

```json
{
    "requestObject" : {  
        "userId": "12345678"
    }
}
```

#### Response
- Status Code: `200`
- Headers:
    - `Content-Type: application/json`

```json
{
  "status": "OK",
  "responseObject": {
    "userAuthMethods": [
      {
        "userId": "12345678",
        "authMethod": "INIT",
        "hasUserInterface": false,
        "displayNameKey": null,
        "config": null
      },
      {
        "userId": "12345678",
        "authMethod": "USER_ID_ASSIGN",
        "hasUserInterface": false,
        "displayNameKey": null,
        "config": null
      },
      {
        "userId": "12345678",
        "authMethod": "USERNAME_PASSWORD_AUTH",
        "hasUserInterface": true,
        "displayNameKey": "method.usernamePassword",
        "config": null
      },
      {
        "userId": "12345678",
        "authMethod": "SHOW_OPERATION_DETAIL",
        "hasUserInterface": true,
        "displayNameKey": "method.showOperationDetail",
        "config": null
      },
      {
        "userId": "12345678",
        "authMethod": "POWERAUTH_TOKEN",
        "hasUserInterface": true,
        "displayNameKey": "method.powerauthToken",
        "config": {
          "activationId": "bfab8028-ff7c-4451-b602-98e1179464cd"
        }
      },
      {
        "userId": "12345678",
        "authMethod": "SMS_KEY",
        "hasUserInterface": true,
        "displayNameKey": "method.smsKey",
        "config": null
      }
    ]
  }
}
```


### Enable an authentication method for given user

Enables an authentication method for given user and lists all authentication methods enabled for given user after the authentication method has been enabled.

<table>
    <tr>
        <td>Method</td>
        <td><code>POST</code></td>
    </tr>
    <tr>
        <td>Resource URI</td>
        <td><code>/user/auth-method</code></td>
    </tr>
</table>

#### Request

The request contains three parameters:
* userId - identification of the user
* authMethod - name of the authentication method
* config - configuration of the authentication method

Currently the only supported configuration is in the POWERAUTH_TOKEN method and it contains activationId, as seen on the sample request below.

- Headers:
    - `Content-Type: application/json`

```json
{
    "requestObject" : {
        "userId": "12345678",
        "authMethod": "POWERAUTH_TOKEN",
        "config": {"activationId": "bfab8028-ff7c-4451-b602-98e1179464cd"}
    }
}
```

For other authentication methods use the following configuration:
```
        "config": null
```

#### Response
- Status Code: `200`
- Headers:
    - `Content-Type: application/json`

```json
{
  "status": "OK",
  "responseObject": {
    "userAuthMethods": [
      {
        "userId": "12345678",
        "authMethod": "INIT",
        "hasUserInterface": false,
        "displayNameKey": null,
        "config": null
      },
      {
        "userId": "12345678",
        "authMethod": "USER_ID_ASSIGN",
        "hasUserInterface": false,
        "displayNameKey": null,
        "config": null
      },
      {
        "userId": "12345678",
        "authMethod": "USERNAME_PASSWORD_AUTH",
        "hasUserInterface": true,
        "displayNameKey": "method.usernamePassword",
        "config": null
      },
      {
        "userId": "12345678",
        "authMethod": "SHOW_OPERATION_DETAIL",
        "hasUserInterface": true,
        "displayNameKey": "method.showOperationDetail",
        "config": null
      },
      {
        "userId": "12345678",
        "authMethod": "POWERAUTH_TOKEN",
        "hasUserInterface": true,
        "displayNameKey": "method.powerauthToken",
        "config": {"activationId": "bfab8028-ff7c-4451-b602-98e1179464cd"}
      },
      {
        "userId": "12345678",
        "authMethod": "SMS_KEY",
        "hasUserInterface": true,
        "displayNameKey": "method.smsKey",
        "config": null
      }
    ]
  }
}
```


### Disable an authentication method for given user

Disables an authentication method for given user and lists all authentication methods enabled for given user after the authentication method has been disabled.

<table>
    <tr>
        <td>Method</td>
        <td><code>DELETE</code></td>
    </tr>
    <tr>
        <td>Resource URI</td>
        <td><code>/user/auth-method</code></td>
    </tr>
</table>

#### Request

- Headers:
    - `Content-Type: application/json`

```json
{
    "requestObject" : {
        "userId": "12345678",
        "authMethod": "POWERAUTH_TOKEN",
        "config": null
    }
}
```

#### Response
- Status Code: `200`
- Headers:
    - `Content-Type: application/json`

```json
{
  "status": "OK",
  "responseObject": {
    "userAuthMethods": [
      {
        "userId": "12345678",
        "authMethod": "INIT",
        "hasUserInterface": false,
        "displayNameKey": null,
        "config": null
      },
      {
        "userId": "12345678",
        "authMethod": "USER_ID_ASSIGN",
        "hasUserInterface": false,
        "displayNameKey": null,
        "config": null
      },
      {
        "userId": "12345678",
        "authMethod": "USERNAME_PASSWORD_AUTH",
        "hasUserInterface": true,
        "displayNameKey": "method.usernamePassword",
        "config": null
      },
      {
        "userId": "12345678",
        "authMethod": "SHOW_OPERATION_DETAIL",
        "hasUserInterface": true,
        "displayNameKey": "method.showOperationDetail",
        "config": null
      },
      {
        "userId": "12345678",
        "authMethod": "SMS_KEY",
        "hasUserInterface": true,
        "displayNameKey": "method.smsKey",
        "config": null
      }
    ]
  }
}
```

## Operations

Operations contain following data:
* **operationName** - name of the operations based on the purpose of the operation - different steps are defined for each operation name (required)
* **operationId** - unique ID of the operation, it is either set while creating an operation or it is generated (field is required, value is optional, for generated operation use null as value)
* **operationData** - arbitrary string which contains data related to this operation, this data is not used during authorization and authentication (required)
* **params** - key-value pairs for additional parameters related to this operation (optional)
* **formData** - data displayed by the UI as well as data gathered from the user responses (required, discussed in details below)

### Operation formData

Operations contain formData which is a generic structure for storing input and output data for the operation.

The formData contains following sections:
* **static data** - this data is set when the operation is created (required)
* **dynamic data** - this data is added as the operation progresses (optional)
* **user input** - this data contains gathered inputs from the user as the authentication and authorization progresses (optional)

The **static part of formData** contains data related to the operation known when operation is initiated. For instance in case of a payment, the static data contains information about the payment such as title, amount, currency, target account and message to display to the user in the following structure:

```json
{
  "formData": {
    "title": {
      "id": "operation.title",
      "value": "Confirm Payment"
    },
    "greeting" : {
      "id" : "operation.greeting",
      "value" : "Hello,\n please confirm following payment:"
    },
    "summary" : {
      "id" : "operation.summary",
      "value" : "Hello, please confirm payment 100 CZK to account 238400856/0300."
    },
    "config" : [ ],
    "parameters": [
      {
        "type": "AMOUNT",
        "id": "operation.amount",
        "label": "Amount",
        "valueFormatType": "AMOUNT",
        "formattedValue": "100.00 CZK",
        "amount": 100,
        "currency": "CZK",
        "currencyId": "operation.currency"
      },
      {
        "type": "KEY_VALUE",
        "id": "operation.account",
        "label": "To Account",
        "valueFormatType": "ACCOUNT",
        "formattedValue": "238400856/0300",
        "value": "238400856/0300"
      },
      {
        "type": "KEY_VALUE",
        "id": "operation.dueDate",
        "label": "Due Date",
        "valueFormatType": "DATE",
        "formattedValue": "Jun 29, 2017",
        "value": "2019-06-29"
      },
      {
        "type": "NOTE",
        "id": "operation.note",
        "label": "Note",
        "valueFormatType": "TEXT",
        "formattedValue": "Utility Bill Payment - 05/2017",
        "note": "Utility Bill Payment - 05/2017"
      },      
    ]
  }
}
```

The usage of static formData:
* **title** - displayed as title on the page with operation details
  * field is required
  * id is the localization key
  * value is the localized text displayed on the page
* **message** - displayed as message on the page with operation details
  * field is required
  * id is the localization key
  * value is the localized text displayed on the page
* **config** - configures individual form fields (e.g. default values, enabled/disabled state, etc.)
  * field is required, however the config list can be empty
* **parameters** - operation parameters which are displayed on the page with operation details
  * field is required, however the parameter list can be empty

Following parameter types are available:
* **AMOUNT** - contains information about amount in this operation including currency
  * field is optional
  * id is used both for field identification as well as the localization key  
  * label is the displayed localized text
  * valueFormatType specifies the format type
  * formattedValue is the formatted value based on format type
  * amount is displayed next to the label
  * currency is displayed next to the amount
  * currencyId is used internally for localization
* **NOTE** - contains text message related to the operation
  * field is optional
  * id is used both for field identification as well as the localization key  
  * label is the displayed localized text
  * valueFormatType specifies the format type
  * formattedValue is the formatted value based on format type
  * note is the text message displayed next to the label
* **KEY_VALUE**
  * field is optional
  * id is used both for field identification as well as the localization key  
  * label is the displayed localized text
  * valueFormatType specifies the format type
  * formattedValue is the formatted value based on format type
  * value is the text displayed next to the label
* **HEADING**
  * field is optional
  * id is used both for field identification as well as the localization key  
  * value contains heading text
  * valueFormatType specifies the format type
  * formattedValue is the formatted heading text based on format type

The **dynamic part of formData** contains additional data which is loaded once the user is authenticated. For instance in case of a payment, the dynamic data can contain choice of bank accounts available for the user with their balances:

```json
{
  "formData": {
    "parameters": [
      {
        "type": "BANK_ACCOUNT_CHOICE",
        "id": "operation.bankAccountChoice",
        "label": "From Account",
        "bankAccounts": [
          {
            "number": "12345678/1234",
            "name": "Běžný účet v CZK",
            "balance": 24394.52,
            "currency": "CZK",
            "usableForPayment": true,
            "unusableForPaymentReason": null
          },
          {
            "number": "87654321/4321",
            "name": "Spořící účet v CZK",
            "balance": 158121.10,
            "currency": "CZK",
            "usableForPayment": true,
            "unusableForPaymentReason": null
          },
          {
            "number": "44444444/1111",
            "name": "Spořící účet v EUR",
            "balance": 1.90,
            "currency": "EUR",
            "usableForPayment": false,
            "unusableForPaymentReason": "Low account balance"
          }
        ]
      }
    ]
  }
}
```
Following parameter types are available:
* **BANK_ACCOUNT_CHOICE**
  * field is optional
  * id is used both for field identification as well as the localization key
  * label is the displayed localized text
  * bankAccounts list is required when BANK_ACCOUNT_CHOICE parameter is specified, however it can be empty

Bank account details:
  * **number** - required, account number in human readable format
  * **name** - required, account name
  * **balance** - required, account balance
  * **currency** - required, account currency
  * **usableForPayment** - required, whether account can be used for payment, in case value is false, unusableForPaymentReason is displayed
  * **unusableForPaymentReason** - optional when usableForPayment = false, otherwise it is required, field explains reason why account is unusable for payment

When dynamic form data is loaded, the formData structure contains following data:

```json
{
  "formData": {
    "dynamicDataLoaded": true
  }
}
```

Dynamic formData may not be loaded because it is required only for specific steps such as operation review. In this case the value is:
```json
{
  "formData": {
    "dynamicDataLoaded": false
  }
}
```

The form fields can be configured in the **config** section as follows:
```json
{
  "formData": {
    "config" : [ {
      "id" : "operation.bankAccountChoice",
      "enabled" : false,
      "defaultValue" : "CZ4043210000000087654321"
    } ]
  }
}
```

Each configuration item contains following fields:
  * **id** - id is used for field identification, same as id used in parameters
  * **enabled** - whether the field is enabled or disabled (default value = true)
  * **defaultValue** - default value of the field (default value = null)

The formData uses userInput JSON structure while **gathering input from the user** as the operation progresses:
```json
{
  "formData": {
    "userInput": {
      "operation.bankAccountChoice": "87654321/4321",
      "operation.bankAccountChoice.disabled": "true",
      "offlineMode.enabled": "true"
    }
  }
}
```

The userInput part of formData is optional - empty value of userInput is:
```json
{
  "formData": {
    "userInput": {
    }
  }
}
```

Chosen authentication method for current step is stored in formData in case it is available:
```json
{
  "formData": {
    "chosenAuthMethod": "POWERAUTH_TOKEN"
  }
}
```

Null value is used when authentication method has not been chosen for current step:
```json
{
  "formData": {
    "chosenAuthMethod": null
  }
}
```

### Create an operation

Creates an operation in Next Step server.

<table>
    <tr>
        <td>Method</td>
        <td><code>POST</code></td>
    </tr>
    <tr>
        <td>Resource URI</td>
        <td><code>/operation</code></td>
    </tr>
</table>

#### Request

- Headers:
    - `Content-Type: application/json`

```json
{
  "requestObject": {
    "operationName": "authorize_payment",
    "operationId": null,
    "operationData": "{\"amount\":100,\"currency\":\"CZK\",\"account\":\"238400856/0300\",\"note\":\"Utility Bill Payment - 05/2017\",\"dueDate\":\"2017-06-29\"}",
    "params": [],
    "formData": {
      "title": {
        "id": "operation.title",
        "value": null
      },
      "greeting": {
        "id": "operation.greeting",
        "value": null
      },
      "summary": {
        "id": "operation.summary",
        "value": null
      },
      "config": [],
      "parameters": [
        {
          "type": "AMOUNT",
          "id": "operation.amount",
          "label": null,
          "valueFormatType": "AMOUNT",
          "formattedValue": null,
          "amount": 100,
          "currency": "CZK",
          "currencyId": "operation.currency"
        },
        {
          "type": "KEY_VALUE",
          "id": "operation.account",
          "label": null,
          "valueFormatType": "ACCOUNT",
          "formattedValue": null,
          "value": "238400856/0300"
        },
        {
          "type": "KEY_VALUE",
          "id": "operation.dueDate",
          "label": null,
          "valueFormatType": "DATE",
          "formattedValue": null,
          "value": "2017-06-29"
        },
        {
          "type": "NOTE",
          "id": "operation.note",
          "label": null,
          "valueFormatType": "TEXT",
          "formattedValue": null,
          "note": "Utility Bill Payment - 05/2017"
        }
      ],
      "dynamicDataLoaded": false,
      "userInput": {}
    }
  }
}
```

#### Response
- Status Code: `200`
- Headers:
    - `Content-Type: application/json`

```json
{
  "status" : "OK",
  "responseObject" : {
    "operationId" : "daf813db-5f98-4338-b62d-518ab64c4757",
    "operationName" : "authorize_payment",
    "result" : "CONTINUE",
    "resultDescription" : null,
    "timestampCreated" : "2018-03-19T09:45:14Z",
    "timestampExpires" : "2018-03-19T09:50:14Z",
    "operationData" : null,
    "steps" : [ {
      "authMethod" : "USER_ID_ASSIGN",
      "params" : [ ]
    }, {
      "authMethod" : "USERNAME_PASSWORD_AUTH",
      "params" : [ ]
    } ],
    "formData" : {
      "title" : {
        "id" : "operation.title",
        "value" : null
      },
      "greeting" : {
        "id" : "operation.greeting",
        "value" : null
      },
      "summary" : {
        "id" : "operation.summary",
        "value" : null
      },
      "config" : [ ],
      "parameters" : [ {
        "type" : "AMOUNT",
        "id" : "operation.amount",
        "label" : null,
        "valueFormatType" : "AMOUNT",
        "formattedValue" : null,
        "amount" : 100,
        "currency" : "CZK",
        "currencyId" : "operation.currency"
      }, {
        "type" : "KEY_VALUE",
        "id" : "operation.account",
        "label" : null,
        "valueFormatType" : "ACCOUNT",
        "formattedValue" : null,
        "value" : "238400856/0300"
      }, {
        "type" : "KEY_VALUE",
        "id" : "operation.dueDate",
        "label" : null,
        "valueFormatType" : "DATE",
        "formattedValue" : null,
        "value" : "2017-06-29"
      }, {
        "type" : "NOTE",
        "id" : "operation.note",
        "label" : null,
        "valueFormatType" : "TEXT",
        "formattedValue" : null,
        "note" : "Utility Bill Payment - 05/2017"
      } ],
      "dynamicDataLoaded" : false,
      "userInput" : { }
    },
    "expired" : false
  }
}
```

### Update an operation

Updates an operation in Next Step server.

<table>
    <tr>
        <td>Method</td>
        <td><code>PUT</code></td>
    </tr>
    <tr>
        <td>Resource URI</td>
        <td><code>/operation</code></td>
    </tr>
</table>

#### Request

- Headers:
    - `Content-Type: application/json`

```json
{
  "requestObject": {
    "operationId": "3e87f071-2f08-4341-9034-47cb5f8a3fb4",
    "userId": "12345678",
    "authMethod": "USERNAME_PASSWORD_AUTH",
    "authStepResult": "CONFIRMED",
    "authStepResultDescription": null,
    "params": []
  }
}
```

#### Response
- Status Code: `200`
- Headers:
    - `Content-Type: application/json`

```json
{
  "status": "OK",
  "responseObject": {
    "operationId": "3e87f071-2f08-4341-9034-47cb5f8a3fb4",
    "operationName": "authorize_payment",
    "userId": "12345678",
    "result": "CONTINUE",
    "resultDescription": null,
    "timestampCreated": "2017-11-19T19:18:11Z",
    "timestampExpires": "2017-11-19T19:23:11Z",
    "steps": [
      {
        "authMethod": "POWERAUTH_TOKEN",
        "params": []
      },
      {
        "authMethod": "SMS_KEY",
        "params": []
      }
    ],
    "expired": false
  }
}
```

### Operation detail

Retrieves detail of an operation in the Next Step server.

<table>
    <tr>
        <td>Method</td>
        <td><code>POST</code></td>
    </tr>
    <tr>
        <td>Resource URI</td>
        <td><code>/operation/detail</code></td>
    </tr>
</table>

#### Request

- Headers:
    - `Content-Type: application/json`

```json
{
  "requestObject" : {
    "operationId": "3e87f071-2f08-4341-9034-47cb5f8a3fb4"
  }
}
```

#### Response
- Status Code: `200`
- Headers:
    - `Content-Type: application/json`

```json
{
  "status" : "OK",
  "responseObject" : {
    "operationId" : "daf813db-5f98-4338-b62d-518ab64c4757",
    "operationName" : "authorize_payment",
    "userId" : null,
    "result" : "CONTINUE",
    "timestampCreated" : "2018-03-19T09:45:15Z",
    "timestampExpires" : "2018-03-19T09:50:15Z",
    "operationData" : "{\"amount\":100,\"currency\":\"CZK\",\"account\":\"238400856/0300\",\"note\":\"Utility Bill Payment - 05/2017\",\"dueDate\":\"2017-06-29\"}",
    "steps" : [ {
      "authMethod" : "USER_ID_ASSIGN",
      "params" : [ ]
    }, {
      "authMethod" : "USERNAME_PASSWORD_AUTH",
      "params" : [ ]
    } ],
    "history" : [ {
      "authMethod" : "INIT",
      "authResult" : "CONTINUE",
      "requestAuthStepResult" : "CONFIRMED"
    } ],
    "formData" : {
      "title" : {
        "id" : "operation.title",
        "value" : null
      },
      "greeting" : {
        "id" : "operation.greeting",
        "value" : null
      },
      "summary" : {
        "id" : "operation.summary",
        "value" : null
      },
      "config" : [ ],
      "parameters" : [ {
        "type" : "AMOUNT",
        "id" : "operation.amount",
        "label" : null,
        "valueFormatType" : "AMOUNT",
        "formattedValue" : null,
        "amount" : 100,
        "currency" : "CZK",
        "currencyId" : "operation.currency"
      }, {
        "type" : "KEY_VALUE",
        "id" : "operation.account",
        "label" : null,
        "valueFormatType" : "ACCOUNT",
        "formattedValue" : null,
        "value" : "238400856/0300"
      }, {
        "type" : "KEY_VALUE",
        "id" : "operation.dueDate",
        "label" : null,
        "valueFormatType" : "DATE",
        "formattedValue" : null,
        "value" : "2017-06-29"
      }, {
        "type" : "NOTE",
        "id" : "operation.note",
        "label" : null,
        "valueFormatType" : "TEXT",
        "formattedValue" : null,
        "note" : "Utility Bill Payment - 05/2017"
      } ],
      "dynamicDataLoaded" : false,
      "userInput" : { }
    },
    "chosenAuthMethod" : null,
    "remainingAttempts" : null,
    "expired" : false
  }
}
```

### List pending operations

Lists pending operation for given user and authentication method.

<table>
    <tr>
        <td>Method</td>
        <td><code>POST</code></td>
    </tr>
    <tr>
        <td>Resource URI</td>
        <td><code>/user/operation/list</code></td>
    </tr>
</table>

#### Request

- Headers:
    - `Content-Type: application/json`

```json
{
  "requestObject" : {
    "userId" : "12345678",
    "authMethod" : "POWERAUTH_TOKEN"
  }
}
```

#### Response
- Status Code: `200`
- Headers:
    - `Content-Type: application/json`

```json
{
  "status" : "OK",
  "responseObject" : [ {
    "operationId" : "07fc3e10-24ed-4938-b172-9c88fb47d6ec",
    "operationName" : "authorize_payment",
    "userId" : "roman",
    "result" : "CONTINUE",
    "timestampCreated" : "2018-03-19T10:10:38Z",
    "timestampExpires" : "2018-03-19T10:15:40Z",
    "operationData" : "{\"amount\":100,\"currency\":\"CZK\",\"account\":\"238400856/0300\",\"note\":\"Utility Bill Payment - 05/2017\",\"dueDate\":\"2017-06-29\"}",
    "steps" : [ ],
    "history" : [ ],
    "formData" : {
      "title" : {
        "id" : "operation.title",
        "value" : null
      },
      "greeting" : {
        "id" : "operation.greeting",
        "value" : null
      },
      "summary" : {
        "id" : "operation.summary",
        "value" : null
      },
      "config" : [ ],
      "parameters" : [ {
        "type" : "AMOUNT",
        "id" : "operation.amount",
        "label" : null,
        "valueFormatType" : "AMOUNT",
        "formattedValue" : null,
        "amount" : 100,
        "currency" : "CZK",
        "currencyId" : "operation.currency"
      }, {
        "type" : "KEY_VALUE",
        "id" : "operation.account",
        "label" : null,
        "valueFormatType" : "ACCOUNT",
        "formattedValue" : null,
        "value" : "238400856/0300"
      }, {
        "type" : "KEY_VALUE",
        "id" : "operation.dueDate",
        "label" : null,
        "valueFormatType" : "DATE",
        "formattedValue" : null,
        "value" : "2017-06-29"
      }, {
        "type" : "NOTE",
        "id" : "operation.note",
        "label" : null,
        "valueFormatType" : "TEXT",
        "formattedValue" : null,
        "note" : "Utility Bill Payment - 05/2017"
      } ],
      "dynamicDataLoaded" : false,
      "userInput" : {
        "operation.bankAccountChoice" : "CZ4012340000000012345678",
        "operation.bankAccountChoice.disabled" : "true"
      }
    },
    "chosenAuthMethod" : null,
    "remainingAttempts" : null,
    "expired" : false
  } ]
}
```

### Update operation formData

Updates operation formData for given operation. Only the userInput part of formData can be currently updated by the clients.

<table>
    <tr>
        <td>Method</td>
        <td><code>PUT</code></td>
    </tr>
    <tr>
        <td>Resource URI</td>
        <td><code>/operation/formData</code></td>
    </tr>
</table>

#### Request

- Headers:
    - `Content-Type: application/json`

```json
{
  "requestObject": {
    "operationId": "61bb3287-70ee-4159-9e62-d085b663c9cd",
    "formData": {
      "title": {
        "id": "operation.title",
        "value": "Confirm Payment"
      },
      "greeting": {
        "id": "operation.greeting",
        "value": "Hello,\n please confirm following payment:"
      },
      "summary": {
        "id": "operation.summary",
        "value": "Hello, please confirm payment 100 CZK to account 238400856/0300."
      },
      "config": [],
      "parameters": [
        {
          "type": "AMOUNT",
          "id": "operation.amount",
          "label": "Amount",
          "valueFormatType": "AMOUNT",
          "formattedValue": "100.00 CZK",
          "amount": 100,
          "currency": "CZK",
          "currencyId": "operation.currency"
        },
        {
          "type": "KEY_VALUE",
          "id": "operation.account",
          "label": "To Account",
          "valueFormatType": "ACCOUNT",
          "formattedValue": "238400856/0300",
          "value": "238400856/0300"
        },
        {
          "type": "KEY_VALUE",
          "id": "operation.dueDate",
          "label": "Due Date",
          "valueFormatType": "DATE",
          "formattedValue": "Jun 29, 2017",
          "value": "2017-06-29"
        },
        {
          "type": "NOTE",
          "id": "operation.note",
          "label": "Note",
          "valueFormatType": "TEXT",
          "formattedValue": "Utility Bill Payment - 05/2017",
          "note": "Utility Bill Payment - 05/2017"
        },
        {
          "type": "BANK_ACCOUNT_CHOICE",
          "id": "operation.bankAccountChoice",
          "label": "From Your Account",
          "bankAccounts": [
            {
              "number": "12345678/1234",
              "accountId": "CZ4012340000000012345678",
              "name": "Běžný účet v CZK",
              "balance": 24394.52,
              "currency": "CZK",
              "usableForPayment": true,
              "unusableForPaymentReason": null
            },
            {
              "number": "87654321/4321",
              "accountId": "CZ4043210000000087654321",
              "name": "Spořící účet v CZK",
              "balance": 158121.1,
              "currency": "CZK",
              "usableForPayment": true,
              "unusableForPaymentReason": null
            },
            {
              "number": "44444444/1111",
              "accountId": "CZ4011110000000044444444",
              "name": "Spořící účet v EUR",
              "balance": 1.9,
              "currency": "EUR",
              "usableForPayment": false,
              "unusableForPaymentReason": "Low account balance"
            }
          ],
          "enabled": true,
          "defaultValue": null
        }
      ],
      "dynamicDataLoaded": true,
      "userInput": {
        "operation.bankAccountChoice": "CZ4012340000000012345678",
        "operation.bankAccountChoice.disabled": "true"
      }
    }
  }
}
```

#### Response
- Status Code: `200`
- Headers:
    - `Content-Type: application/json`

```json
{
  "status" : "OK",
  "responseObject" : null
}
```

### Set chosen authentication method

Sets chosen authentication method for current operation step.

<table>
    <tr>
        <td>Method</td>
        <td><code>PUT</code></td>
    </tr>
    <tr>
        <td>Resource URI</td>
        <td><code>/operation/chosenAuthMethod</code></td>
    </tr>
</table>

#### Request

- Headers:
    - `Content-Type: application/json`

```json
{
  "requestObject": {
    "operationId": "3e87f071-2f08-4341-9034-47cb5f8a3fb4",
    "chosenAuthMethod": "POWERAUTH_TOKEN"
  }
}
```

#### Response
- Status Code: `200`
- Headers:
    - `Content-Type: application/json`

```json
{
  "status" : "OK",
  "responseObject" : null
}
