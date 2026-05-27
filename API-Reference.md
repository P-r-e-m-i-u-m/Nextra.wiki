# API Reference

> Last updated: 2026-05-27

## Authentication

### POST /auth/login
Authenticate user and return JWT token.

**Request**
```json
{
  "email": "user@example.com",
  "password": "securepassword"
}
```

**Response 200**
```json
{
  "token": "eyJhbGciOiJIUzI1NiJ9...",
  "expiresIn": 3600,
  "user": { "id": 1, "email": "user@example.com", "role": "user" }
}
```

### POST /auth/refresh
Refresh an existing JWT token.

**Headers**
```
Authorization: Bearer <token>
```

**Response 200**
```json
{
  "token": "eyJhbGciOiJIUzI1NiJ9...",
  "expiresIn": 3600
}
```

### POST /auth/logout
Invalidate current JWT token.

## Users

### GET /users/:id
Get user by ID. Requires authentication.

**Headers**
```
Authorization: Bearer <token>
X-Request-ID: req-abc123
```

**Response 200**
```json
{
  "id": 1,
  "email": "user@example.com",
  "role": "user",
  "createdAt": "2026-01-01T00:00:00Z"
}
```

**Error Responses**
| Status | Code | Description |
|--------|------|-------------|
| 401 | UNAUTHORIZED | Missing or invalid token |
| 403 | FORBIDDEN | Insufficient permissions |
| 404 | NOT_FOUND | User does not exist |
| 429 | TOO_MANY_REQUESTS | Rate limit exceeded |
| 500 | INTERNAL_ERROR | Server error |
