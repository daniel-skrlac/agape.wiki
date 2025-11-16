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
  "password": "DSkrlac-2805"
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
  "password": "DSkrlac-2805"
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
    "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiJ9...",
    "tokenType": "Bearer",
    "expiresIn": 86400
  }
}
```

---

## Using the Token

Add this header to protected endpoints:

```
Authorization: Bearer <token>
```

---
