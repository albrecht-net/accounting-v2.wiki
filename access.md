# Manage user API tokens

- Create new access token or session cookie to access the API
- Invalidate access token for authenticated user

---

## Create new access token

**Method** : `POST`

**URL** : `/api/account/access`

**Auth required** : no

---

### Request

**Path Parameters**

**Body**
| Parameter | Type | Required | Default | Description |
|---        |---   |---       |---      |---          |
| username | string | x | n/a ||
| password | string | x | n/a ||
| remember | boolean || false | On true set session maximum age to configuration value 'session.max_lifetime'. On false the session invalidates after inactivity based of the configuration value set at 'session.inactive_time'. |

**Request Sample**
```HTTP
POST /api/account/access HTTP/2
Content-Type: application/json
Host: https://accounting.tld
{
  "username": "username",
  "password": "yourpassword",
  "remember": false
}
```

### Successful response

**Status code** : `200 OK`

```JSON
{
    "error": [],
    "result": {
        "session_id": "3e61cad2f7ca84fc6616a819bc7999d5a79ce6c29cc29a70d1f2edd525cc550e"
    },
    "result_info": [],
    "success": true
}
```

Additional session cookie will be sent in http response header:
```HTTP
set-cookie: sid=3e61cad2f7ca84fc6616a819bc7999d5a79ce6c29cc29a70d1f2edd525cc550e; path=/; secure; HttpOnly; SameSite=strict
```

If request parameter 'remeber' is set to true, the cookie will be sent with additional Max-age or Expires attributes: 
```HTTP
set-cookie: sid=3e61cad2f7ca84fc6616a819bc7999d5a79ce6c29cc29a70d1f2edd525cc550e; expires=Mon, 27 May 2024 15:15:15 GMT; Max-Age=864000; path=/; secure; HttpOnly; SameSite=strict
```

### Error response

**Status code** : `401 Unauthorized`

```JSON
{
    "error": {
        "code": null,
        "message": "Invalid user credentials."
    },
    "result": [],
    "result_info": [],
    "success": false
}
```

## Delete existing access token

**Method** : `DELETE`

**URL** : `/api/account/access`

**Auth required** : yes

---

### Request

**Path Parameters**

**Body**

**Request Sample**
```HTTP
DELETE /api/account/access HTTP/2
Content-Type: application/json
Host: https://accounting.tld
Cookie: sid=yoursessiontoken
{}
```

### Successful response

**Status code** : `200 OK`

```JSON
{
    "error": [],
    "result": [],
    "result_info": [],
    "success": true
}
```
