# Manage user journal database

- Add / update credentials of user journal database
- Verify status of existing user journal database
- Remove credentials of existing user journal database

---

## Link user journal database

**Method** : `PUT`

**URL** : `/api/account/database`

**Auth required** : yes

---

### Request

**Body**
| Parameter | Type | Required | Default | Description |
|---        |---   |---       |---      |---          |
| db_host | string | x | n/a | Can be either a host name or an IP address. |
| db_port | integer | x | n/a | The port number to attempt to connect to the MySQL server. |
| db_username | string | x | n/a | The MySQL username. |
| db_passowrd | string | x | n/a | The MySQL password. |
| db_name | string | x | n/a | The database containing the journal. |
| force | boolean || false | Store journal database credentials even if the automated connection test has failed. |

**Request Sample**
```HTTP
PUT /api/account/database HTTP/2
Content-Type: application/json
Host: https://accounting.tld
Authorization: Bearer yoursessiontoken
{
  "db_host": "user-journal.db.tld",
  "db_port": 3306,
  "db_username": "journaldbuser",
  "db_password": "journaldbpass",
  "db_name": "myjournal",
  "force": false
}
```

### Successful response

**Status code** : `201 Created`

Returns the version of the MySQL server if connection check is successfull.
```JSON
{
    "error": [],
    "result": {
        "server_info": "10.11.6-MariaDB-0+deb12u1"
    },
    "result_info": [],
    "success": true
}
```

### Error response

**Status code** : `400 Bad Request`

```JSON
{
    "error": {
        "code": 2002,
        "message": "Cannot connect to user database, check given credentials. MySQL said: #2002 - php_network_getaddresses: getaddrinfo for user-journal.db.tld failed: No address associated with hostname"
    },
    "result": {
        "server_info": "unknown"
    },
    "result_info": [],
    "success": false
}
```

## View stored database connection

**Method** : `GET`

**URL** : `/api/account/database`

**Auth required** : yes

---

### Request

**Request Sample**
```HTTP
GET /api/account/database HTTP/2
Content-Type: application/json
Host: https://accounting.tld
Authorization: Bearer yoursessiontoken
{}
```

### Successful response

**Status code** : `200 OK`

Returns the version of the MySQL server if connection check is successfull.
```JSON
{
    "error": [],
    "result": {
        "db_host": "user-journal.db.tld",
        "db_port": 3306,
        "db_username": "journaldbuser",
        "db_name": "myjournal",
        "server_info": "10.11.6-MariaDB-0+deb12u1"
    },
    "result_info": [],
    "success": true
}
```

Return MySQL error code and message if connection check fails.
```JSON
{
    "error": {
        "code": 2002,
        "message": "Cannot establish test connenction to user database. MySQL said: #2002 - php_network_getaddresses: getaddrinfo for user-journal.db.tld failed: No address associated with hostname"
    },
    "result": {
        "db_host": "user-journal.db.tld",
        "db_port": 3306,
        "db_username": "journaldbuser",
        "db_name": "myjournal",
        "server_info": "unknown"
    },
    "result_info": [],
    "success": true
}
```

Connection test fails if no credentials are stored.
```JSON
{
    "error": {
        "code": 0,
        "message": "Cannot establish test connenction to user database. MySQL said: #0 - No user database credentials found for current user."
    },
    "result": {
        "db_host": null,
        "db_port": null,
        "db_username": null,
        "db_name": null,
        "server_info": "unknown"
    },
    "result_info": [],
    "success": true
}
```

## Remove link to journal database

**Method** : `DELETE`

**URL** : `/api/account/database`

**Auth required** : yes

---

### Request

**Request Sample**
```HTTP
DELETE /api/account/database HTTP/2
Content-Type: application/json
Host: https://accounting.tld
Authorization: Bearer yoursessiontoken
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
