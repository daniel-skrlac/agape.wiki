# Register User

### POST `/api/v1/auth/register`
**Auth required:** No  
**Body:** JSON

---

## Request Body

```json
{
  "name": "Daniel Škrlac",
  "username": "dskrlac",
  "password": "2805"
}
```

### Fields

| Field     | Type   | Required | Description                 |
|-----------|--------|----------|-----------------------------|
| name      | string | yes      | Full name                   |
| username  | string | yes      | Unique username             |
| password  | string | yes      | User's plaintext password   |

---

## Successful Response (200)

```json
{
  "success": true,
  "message": "User registered. Please log in.",
  "statusCode": 200,
  "data": {
    "userId": 1,
    "username": "dskrlac",
    "name": "Daniel Škrlac"
  }
}
```

---

# Login

### POST `/api/v1/auth/login`
**Auth required:** No  
**Body:** JSON

---

## Request Body

```json
{
  "username": "dskrlac",
  "password": "2805"
}
```

### Fields

| Field     | Type   | Required | Description           |
|-----------|--------|----------|-----------------------|
| username  | string | yes      | Existing username     |
| password  | string | yes      | User's password       |

---

## Successful Response (200)

```json
{
  "success": true,
  "message": "Login successful.",
  "statusCode": 200,
  "data": {
    "userId": 1,
    "username": "dskrlac",
    "name": "Daniel Škrlac",
    "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiJ9..."
  }
}
```

---

## Using the Token

Add this header to protected endpoints:

```
Authorization: Bearer <token>



# Get Partners

### GET `/api/v1/partners`
**Auth required:** Yes (`Authorization: Bearer <token>`)  
**Body:** None

---

## Query Parameters

```text
/api/v1/partners?tenantId=1&statusId=1&nameContains=ana&taxNumber=12345678901&activeOnly=true&page=0&size=10
```

### Fields

| Param        | Type    | Required | Default | Description                                                              |
|--------------|---------|----------|---------|--------------------------------------------------------------------------|
| tenantId     | number  | no       | —       | Filters by tenant (`KORISNIK_ID`)                                       |
| statusId     | number  | no       | —       | Filters by `STATUSID`                                                   |
| nameContains | string  | no       | —       | Case-insensitive search in name (`NAZIV LIKE %value%`)                  |
| taxNumber    | string  | no       | —       | Exact match on tax number (`OIB`)                                       |
| activeOnly   | boolean | no       | —       | If `true`, filters to `NVL(AKTIVAN, 1) = 1`                             |
| page         | number  | no       | `0`     | Zero-based page index (0 = first page)                                  |
| size         | number  | no       | `10`    | Page size (number of items per page)                                    |

---

## Example Request

```http
GET /api/v1/partners?tenantId=1&activeOnly=true&page=0&size=10 HTTP/1.1
Host: localhost:8080
Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiJ9...
Accept: application/json
```

---

## Successful Response (200)

```json
{
  "success": true,
  "message": "OK",
  "statusCode": 200,
  "data": {
    "items": [
      {
        "id": 530,
        "tenantId": 1,
        "statusId": 0,
        "partnerNumber": 3,
        "taxNumber": "00-0506-???",
        "name": "ANONIMNA DONACIJA",
        "address": null,
        "postalCode": "     ",
        "city": null,
        "active": true,
        "createdAt": "2024-01-30",
        "updatedAt": "2025-01-02"
      },
      {
        "id": 2025,
        "tenantId": 1,
        "statusId": 1,
        "partnerNumber": 2233,
        "taxNumber": "00-2233-???",
        "name": "Adim Ramadani",
        "address": "Zrinskih i Frankopana 5",
        "postalCode": "42000",
        "city": "VARAŽDIN",
        "active": true,
        "createdAt": "2024-01-30",
        "updatedAt": "2025-01-02"
      }
    ],
    "page": 0,
    "size": 10,
    "total": 1396
  }
}
```

---

# Get Partner by ID

### GET `/api/v1/partners/{id}`
**Auth required:** Yes (`Authorization: Bearer <token>`)  
**Body:** None

---

## Path Parameters

| Param | Type   | Required | Description                         |
|-------|--------|----------|-------------------------------------|
| id    | number | yes      | Partner internal ID (`PARTNER_ID`) |

---

## Example Request

```http
GET /api/v1/partners/125 HTTP/1.1
Host: localhost:8080
Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiJ9...
Accept: application/json
```

---

## Successful Response (200)

```json
{
  "success": true,
  "message": "OK",
  "statusCode": 200,
  "data": {
    "id": 125,
    "tenantId": 1,
    "statusId": 0,
    "partnerNumber": 10,
    "taxNumber": "00-0028-???",
    "name": "II. O.Š. VARAŽDIN",
    "address": null,
    "postalCode": "     ",
    "city": null,
    "active": true,
    "createdAt": "2024-01-30",
    "updatedAt": "2025-01-02"
  }
}
```

---

## Error Response (404 – Not Found)

```json
{
  "success": false,
  "message": "Partner 9999 not found.",
  "statusCode": 404
}
```
```markdown
# Dispatch Note API

All endpoints require authentication.  
Include:

```
Authorization: Bearer <token>
```

---

# Search Dispatch Notes

### GET `/api/v1/dispatch-note`
**Auth required:** Yes  
**Body:** None  
**Accepts:** Query parameters

---

## Query Parameters

| Param      | Type      | Required | Default | Description                                                             |
|------------|-----------|----------|---------|-------------------------------------------------------------------------|
| documentId | number    | yes      | —       | SD_GLAVA.DOKUMENT_ID (logical document slot)                            |
| createdBy  | number    | no       | —       | SD_GLAVA.IZRADIO                                                        |
| partnerId  | number    | no       | —       | SD_GLAVA.PARTNER_ID                                                     |
| dateFrom   | date      | no       | —       | SD_GLAVA.DATUM_DOKUMENTA >=                                             |
| dateTo     | date      | no       | —       | SD_GLAVA.DATUM_DOKUMENTA <=                                             |
| page       | number    | no       | 0       | Page index                                                              |
| size       | number    | no       | 10      | Page size                                                               |

---

## Example Request

```
GET /api/v1/dispatch-note?documentId=3&page=0&size=10
Authorization: Bearer <token>
```

---

## Successful Response (200)

```json
{
  "success": true,
  "message": "OK",
  "statusCode": 200,
  "data": {
    "items": [
      {
        "id": 55121,
        "documentId": 3,
        "documentNumber": "3-0001521/2025",
        "documentDate": "2025-01-10",
        "partnerId": 2025,
        "partnerName": "Adim Ramadani",
        "createdBy": 1,
        "status": "POSTED"
      }
    ],
    "page": 0,
    "size": 10,
    "total": 257
  }
}
```

---

# Get One Dispatch Note

### GET `/api/v1/dispatch-note/{id}`

---

## Path Parameter

| Field | Type   | Required | Description                               |
|-------|--------|----------|-------------------------------------------|
| id    | number | yes      | ID of dispatch note (SD_GLAVA.SD_ID)      |

---

## Successful Response (200)

```json
{
  "success": true,
  "message": "OK",
  "statusCode": 200,
  "data": {
    "id": 55121,
    "documentId": 3,
    "documentNumber": "3-0001521/2025",
    "documentDate": "2025-01-10",
    "partnerId": 2025,
    "partnerName": "Adim Ramadani",
    "createdBy": 1,
    "status": "POSTED",
    "items": [
      {
        "itemId": 221,
        "quantity": 5.0,
        "nameId": 18,
        "unitOfMeasureId": 2,
        "valueAddedTaxId": 1
      }
    ]
  }
}
```

---

# Create (Book) a Dispatch Note

### POST `/api/v1/dispatch-note`
**Auth required:** Yes  
**Body:** JSON

---

## Request Body

```json
{
  "documentId": 3,
  "documentDate": "2025-01-15",
  "partnerId": 2025,
  "draft": false,
  "items": [
    { "itemId": 551, "quantity": 2 },
    { "itemId": 221, "quantity": 5 }
  ]
}
```

### Fields

| Field        | Type      | Required | Description                                                              |
|--------------|-----------|----------|--------------------------------------------------------------------------|
| documentId   | number    | yes      | Logical document slot (SD_GLAVA.DOKUMENT_ID)                             |
| documentDate | date      | no       | If missing → Oracle trigger assigns                                      |
| partnerId    | number    | yes      | FK → PARTNERI.PARTNER_ID                                                 |
| draft        | boolean   | no       | `true` = save as DRAFT, `false` = POST immediately                        |
| items        | array     | yes      | At least one line                                                        |
| items[].itemId | number  | yes      | Item (ARTIKL_ID)                                                         |
| items[].quantity | number| yes (>0) | Quantity                                                                 |

---

## Successful Response (200)

```json
{
  "success": true,
  "message": "Dispatch note booked (POSTED).",
  "statusCode": 200,
  "data": {
    "id": 55130,
    "documentId": 3,
    "documentNumber": "3-0001529/2025",
    "documentDate": "2025-01-15",
    "partnerId": 2025,
    "status": "POSTED"
  }
}
```

---

# Bulk Create Dispatch Notes

### POST `/api/v1/dispatch-note/bulk`
**Auth required:** Yes  
**Body:** JSON array

---

## Example Request

```json
[
  {
    "documentId": 3,
    "partnerId": 2025,
    "draft": false,
    "items": [
      { "itemId": 551, "quantity": 2 }
    ]
  },
  {
    "documentId": 3,
    "partnerId": 1556,
    "draft": true,
    "items": [
      { "itemId": 221, "quantity": 1 }
    ]
  }
]
```

---

## Example Response (200)

```json
{
  "success": true,
  "message": "Bulk dispatch processed.",
  "statusCode": 200,
  "data": [
    {
      "id": 55131,
      "documentId": 3,
      "documentNumber": "3-0001530/2025",
      "status": "POSTED"
    },
    {
      "id": 55132,
      "documentId": 3,
      "documentNumber": "3-0001531/2025",
      "status": "DRAFT"
    }
  ]
}
```

---

# Update Dispatch Note (Draft or Cancel)

### PUT `/api/v1/dispatch-note/{id}`
**Auth required:** Yes  
**Body:** JSON

---

## Request Body (Editing Draft)

```json
{
  "partnerId": 2025,
  "overrideNote": "Corrected quantities",
  "items": [
    { "itemId": 551, "quantity": 3 },
    { "itemId": 221, "quantity": 2 }
  ]
}
```

---

## Request Body (Cancel Posted Dispatch)

```json
{
  "cancel": true,
  "cancelReason": "Wrong customer"
}
```

---

## Successful Response — Updated Draft

```json
{
  "success": true,
  "message": "Draft dispatch updated.",
  "statusCode": 200,
  "data": {
    "id": 55121,
    "status": "DRAFT"
  }
}
```

---

## Successful Response — Cancelled

```json
{
  "success": true,
  "message": "Dispatch cancelled.",
  "statusCode": 200,
  "data": {
    "id": 55121,
    "status": "CANCELLED"
  }
}
```

