This chapter will describe Mobile Token REST API.

In meanwhile you can access the generated REST API documentation in deployed Web Flow:

```
http[s]://[host]:[port]/powerauth-webflow/swagger-ui.html
```

## Mobile API Error Codes

List of error codes in Mobile Token API:

| Code | Description |
|---|---|
| `INVALID_REQUEST` | HTTP status code: 400 - BAD_REQUEST, Invalid request sent - missing request object in request |
| `INVALID_ACTIVATION` | HTTP status code: 400 - BAD_REQUEST, Activation is not valid (it is different from configured activation) |
| `POWERAUTH_AUTH_FAIL` | HTTP status code: 401 - UNAUTHORIZED, PowerAuth authentication failed |
| `OPERATION_ALREADY_FINISHED` | HTTP status code: 400 - BAD_REQUEST, Operation is already finished |
| `OPERATION_ALREADY_FAILED` | HTTP status code: 400 - BAD_REQUEST, Operation is already failed |
| `OPERATION_EXPIRED` | HTTP status code: 400 - BAD_REQUEST, Operation is expired |

## Mobile Token API Endpoints

### Get Pending Operations

Get the list with all operations that are pending confirmation.

<table>
    <tr>
        <td>Method</td>
        <td><code>POST</code></td>
    </tr>
    <tr>
        <td>Resource URI</td>
        <td><code>/api/auth/token/app/operation/list</code></td>
    </tr>
</table>

#### Request

- Headers:
    - `Content-Type: application/json`
    - `X-PowerAuth-Token: ...`

```json
{
}
```

#### Response 
- Status Code: `200`
- Headers:
    - `Content-Type: application/json`

```json
{
  "status": "OK",
  "responseObject": [
    {
      "id": "10de0b9c-791f-4e9f-93c4-e2203951c307",
      "data": "{\"amount\":\"100.00\",\"currency\":\"CZK\",\"account\":\"CZ1200000055000000000123\"}",
      "timestampCreated": "2018-03-21T15:37:37Z",
      "timestampExpires": "2018-03-21T15:47:37Z",
      "allowedSignatureType": {
          "type": "multifactor",
          "factors": ["possession_knowledge", "possession_biometry"]
      },
      "formData": {
          "title": "Confirm payment",
          "message": "Please confirm payment of 100 CZK to account 1234567890/5500.",
          "attributes": [
             {
               "type": "AMOUNT",
               "id": "payment.amount",
               "label": "Amount",
               "amount": 100.00,
               "currency": "CZK"
             },
             {
               "type": "KEY_VALUE",
               "id": "payment.account",
               "label": "To Account",
               "value": 1234567890/5500
             },
             {
               "type": "NOTE",
               "id": "payment.note",
               "label": "Note",
               "note": "Rent - May 2018"
             }
          ]
      }
    }
  ]
}
```

### Confirm Operation

Confirms an operation with given ID and data. This endpoint requires a signature of a type specified by the operation.

<table>
    <tr>
        <td>Method</td>
        <td><code>POST</code></td>
    </tr>
    <tr>
        <td>Resource URI</td>
        <td><code>/api/auth/token/app/operation/authorize</code></td>
    </tr>
</table>

#### Request

- Headers:
    - `Content-Type: application/json`
    - `X-PowerAuth-Signature: ...`

```json
{
  "requestObject": {
      "id": "10de0b9c-791f-4e9f-93c4-e2203951c307",
      "data": "{\"amount\":\"100.00\",\"currency\":\"CZK\",\"account\":\"CZ1200000055000000000123\"}"
  }
}
```

#### Response 
- Status Code: `200`
- Headers:
    - `Content-Type: application/json`

```json
{
  "status": "OK"
}
```

### Reject Operation

Reject an operation with given ID, with a provided reason.

<table>
    <tr>
        <td>Method</td>
        <td><code>POST</code></td>
    </tr>
    <tr>
        <td>Resource URI</td>
        <td><code>/api/auth/token/app/operation/cancel</code></td>
    </tr>
</table>

#### Request

- Headers:
    - `Content-Type: application/json`
    - `X-PowerAuth-Signature: ...`

```json
{
  "requestObject": {
      "id": "10de0b9c-791f-4e9f-93c4-e2203951c307",
      "reason": "INCORRECT_DATA"
  }
}
```

#### Response 
- Status Code: `200`
- Headers:
    - `Content-Type: application/json`

```json
{
  "status": "OK"
}
```