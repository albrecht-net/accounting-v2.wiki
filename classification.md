# 'classification' records in user database

- Get details of one classification by ID
- Get list of classification
- Create new classification
- Update existing classification by ID
- Delete existing classification by ID

---

## Get classification details

**Method** : `GET`

**URL** : `/api/classification/{classification_id}`

**Auth required** : yes

---

### Request

**Path Parameters**
| Parameter | Type | Required | Default | Description |
|---        |---   |---       |---      |---          |
| id | integer | x | n/a | ID of classification record. |

**Body**

**Request Sample**
```HTTP
GET /api/classification/{classification_id} HTTP/2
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
    "result": [
        {
            "classificationID": 1,
            "label": "classification.label",
            "active": true
        }
    ],
    "result_info": {
        "count": 1,
        "total": 8,
        "page": 1,
        "per_page": 100
    },
    "success": true
}
```

## List classifications

**Method** : `GET`

**URL** : `/api/classification`

**Auth required** : yes

---

### Request

**Path Parameters**

**Body**
| Parameter | Type | Required | Default | Description |
|---        |---   |---       |---      |---          |
| active | boolean || n/a | Whether the classification is marked as active. |
| direction | string || asc | Direction to order classification records in. [`asc`, `desc`] |
| label | string || n/a | Exact value of the classification record label. |
| label.contains | string || n/a | Substring of the classification record label. Label filters are case-insensitive.<br>Patterns may use the following wildcard characters:<br>- % matches any number of characters, including zero.<br>- _ matches any single character. |
| label.endswith | string || n/a | Suffix of the classification record label. Label filters are case-insensitive.<br>Patterns may use the following wildcard characters:<br>- % matches any number of characters, including zero.<br>- _ matches any single character. |
| label.startswith | string || n/a | Prefix of the classification record label. Label filters are case-insensitive.<br>Patterns may use the following wildcard characters:<br>- % matches any number of characters, including zero.<br>- _ matches any single character. |
| match | string || all | Whether to match all search requirements or at least one (any). If set to `all`, acts like a logical AND between filters. If set to `any`, acts like a logical OR instead. |
| order | string || classificationID | Field to order classification records by. [`classificationID`, `label`, `active`] |
| page | integer || 1 | Page number of paginated results. |
| per_page | integer || 100 | Number of classification records per page. |

**Request Sample**
```HTTP
GET /api/classification HTTP/2
Content-Type: application/json
Host: https://accounting.tld
Authorization: Bearer yoursessiontoken
{
    "active": false,
    "label.startswith": "classification.",
    "per_page": 10
}
```

### Successful response

**Status code** : `200 OK`

```JSON
{
    "error": [],
    "result": [
        {
            "classificationID": 2,
            "label": "classification.label2",
            "active": false
        },
        {
            "classificationID": 5,
            "label": "classification.5label",
            "active": false
        },
        {
            "classificationID": 6,
            "label": "classification.6label6",
            "active": false
        }
    ],
    "result_info": {
        "count": 3,
        "total": 8,
        "page": 1,
        "per_page": 10
    },
    "success": true
}
```

## Create classification

**Method** : `POST`

**URL** : `/api/classification`

**Auth required** : yes

---

### Request

**Path Parameters**

**Body**
| Parameter | Type | Required | Default | Description |
|---        |---   |---       |---      |---          |
| active | boolean || n/a | Whether the classification is marked as active. |
| label | string || n/a | Value of the classification label. |

**Request Sample**
```HTTP
POST /api/classification HTTP/2
Content-Type: application/json
Host: https://accounting.tld
Authorization: Bearer yoursessiontoken
{
    "active": true,
    "label": "new.classification"
}
```

### Successful response

**Status code** : `201 Created`

```JSON
{
    "error": [],
    "result": [
        {
            "classificationID": 9,
            "label": "new.classification",
            "active": true
        }
    ],
    "result_info": {
        "count": 1,
        "total": 9,
        "page": null,
        "per_page": null
    },
    "success": true
}
```

## Update classification

**Method** : `PATCH`

**URL** : `/api/classification`

**Auth required** : yes

---

### Request

**Path Parameters**
| Parameter | Type | Required | Default | Description |
|---        |---   |---       |---      |---          |
| id | integer | x | n/a | ID of classification record. |

**Body**
| Parameter | Type | Required | Default | Description |
|---        |---   |---       |---      |---          |
| active | boolean || n/a | Whether the classification is marked as active. |
| label | string || n/a | Value of the classification label. |

**Request Sample**
```HTTP
PATCH /api/classification HTTP/2
Content-Type: application/json
Host: https://accounting.tld
Authorization: Bearer yoursessiontoken
{
    "active": false,
    "label": "new.classification"
}
```

### Successful response

**Status code** : `201 Created`

```JSON
{
    "error": [],
    "result": [
        {
            "classificationID": 9,
            "label": "new.classification",
            "active": false
        }
    ],
    "result_info": {
        "count": 1,
        "total": 9,
        "page": null,
        "per_page": null
    },
    "success": true
}
```


## Delete classification

**Method** : `DELETE`

**URL** : `/api/classification/{classification_id}`

**Auth required** : yes

---

### Request

**Path Parameters**
| Parameter | Type | Required | Default | Description |
|---        |---   |---       |---      |---          |
| id | integer | x | n/a | ID of classification record. |

**Body**

**Request Sample**
```HTTP
DELETE /api/classification/{classification_id} HTTP/2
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
    "message": [],
    "result": {
        "classificationID": 9
    },
    "result_info": [],
    "success": true
}
```