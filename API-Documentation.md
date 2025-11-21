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


