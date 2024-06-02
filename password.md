# Change user password

- Change user password to new one
- Invalidates all active user sessions after successfull password change

---

## Change user password

**Method** : `PUT`

**URL** : `/api/account/password`

**Auth required** : yes

---

### Request

**Path Parameters**

**Body**
| Parameter | Type | Required | Default | Description |
|---        |---   |---       |---      |---          |
| password_old | string | x | n/a ||
| password_new | string | x | n/a | New password must not match old password. |

**Request Sample**
```HTTP
PUT /api/account/password HTTP/2
Content-Type: application/json
Host: https://accounting.tld
{
    "password_old": "yourpassword",
    "password_new": "yournewpassword"
}
```

### Successful response

**Status code** : `205 Reset Content`

```JSON
{
    "error": [],
    "result": [],
    "result_info": [],
    "success": true
}
```
