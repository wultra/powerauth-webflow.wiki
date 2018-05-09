---
layout: page
title: Mobile Push Registration API
---

In order to register mobile device to the push notifications, following endpoints are published.

## Endpoints

### Register for Push Notifications

Registers a device to push notifications.

<table>
    <tr>
        <td>Method</td>
        <td><code>POST</code></td>
    </tr>
    <tr>
        <td>Resource URI</td>
        <td><code>/api/push/device/register</code></td>
    </tr>
</table>

#### Request

- Headers:
    - `Content-Type: application/json`
    - `X-PowerAuth-Token: ...`

```json
{
  "requestObject": {
      "platform": "ios",
      "token": "10de0b9c-791f-4e9f-93c4-e2203951c307"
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
