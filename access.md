# Manage user API tokens

- Create new tokens to access the API with cookie or access key
- Invalidate one or all access token for selected user

---

## Create new access token

**Method** : POST

**URL** : /api/account/access

**Auth required** : false

### Request body
| name | data type | description |
|---   |---        |---          |
| username | string | Required. |
| password | string | Required. |
| remember | boolean | Optional. Default: false |

#### Request Sample: http

  ```HTTP
  POST /client/v4/zones/zone_identifier/dns_records HTTP/1.1
  Content-Type: application/json
  Host: https://accounting.tld
  {
    "username": "",
    "password": "example.com",
    "remember": false
  }
  ```

### Responses
