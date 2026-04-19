# API Reference

Complete API endpoint documentation for Portfolio Manager.

## Base URL

```
http://localhost:8000
```

## Authentication

Most endpoints require JWT authentication. Include the token in the Authorization header:

```
Authorization: Bearer <access_token>
```

## Endpoints

### System

#### Health Check
```http
GET /health
```

No authentication required.

**Response:**
```json
{
  "status": "healthy",
  "timestamp": "2026-04-19T06:15:46.068396",
  "transactions_count": 0
}
```

#### Root
```http
GET /
```

No authentication required.

**Response:**
```json
{
  "service": "Portfolio Manager API",
  "version": "0.1.2",
  "description": "Resource accumulation and warehouse portfolio management",
  "auth_enabled": true
}
```

### Authentication

#### Login
```http
POST /auth/login
Content-Type: application/x-www-form-urlencoded
```

**Parameters:**
- `username` (string, required)
- `password` (string, required)

**Response:**
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "bearer",
  "expires_in": 1800
}
```

#### Register
```http
POST /auth/register
Content-Type: application/json
```

**Request Body:**
```json
{
  "username": "newuser",
  "password": "secret123"
}
```

**Response:**
```json
{
  "id": 2,
  "username": "newuser",
  "is_active": true,
  "created_at": "2026-04-19T06:17:42.157418"
}
```

**Errors:**
- `409` - Username already exists
- `422` - Validation error

#### Get Current User
```http
GET /auth/me
Authorization: Bearer <token>
```

**Response:**
```json
{
  "id": 1,
  "username": "admin",
  "is_active": true,
  "created_at": "2026-04-19T06:16:32.118162"
}
```

### Transactions

#### Create Transaction
```http
POST /transactions
Content-Type: application/json
Authorization: Bearer <token>
```

**Request Body:**
```json
{
  "name": "BTC",
  "cost": 70000,
  "qty": 0.00001,
  "cost_units": "USD",
  "direction": "in",
  "counterpart_id": "TEST",
  "notes": "Will check"
}
```

**Response (201):**
```json
{
  "name": "BTC",
  "cost": 70000,
  "qty": 0.00001,
  "cost_units": "USD",
  "direction": "in",
  "counterpart_id": "TEST",
  "notes": "Will check",
  "id": 1,
  "timestamp": "2026-04-19T06:22:41.768193",
  "total_value": 0.7
}
```

#### List Transactions
```http
GET /transactions
Authorization: Bearer <token>
```

**Query Parameters:**
- `name` (string, optional) - Filter by item name
- `direction` (string, optional) - Filter by direction (`in` or `out`)
- `counterpart_id` (string, optional) - Filter by counterpart
- `skip` (int, optional) - Pagination offset (default: 0)
- `limit` (int, optional) - Pagination limit (default: 100)

**Response:**
```json
[
  {
    "id": 1,
    "name": "BTC",
    "cost": 70000,
    "qty": 0.00001,
    "cost_units": "USD",
    "direction": "in",
    "counterpart_id": "TEST",
    "notes": "Will check",
    "timestamp": "2026-04-19T06:22:41.768193",
    "total_value": 0.7
  }
]
```

#### Get Transaction
```http
GET /transactions/{id}
Authorization: Bearer <token>
```

**Response:** Single transaction object

**Errors:**
- `404` - Transaction not found

#### Update Transaction
```http
PUT /transactions/{id}
Content-Type: application/json
Authorization: Bearer <token>
```

**Request Body:** (all fields optional)
```json
{
  "name": "Updated Name",
  "cost": 75000,
  "qty": 0.00002,
  "notes": "Updated notes"
}
```

**Response:** Updated transaction object

**Errors:**
- `404` - Transaction not found

#### Delete Transaction
```http
DELETE /transactions/{id}
Authorization: Bearer <token>
```

**Response:** `204 No Content`

**Errors:**
- `404` - Transaction not found

### Holdings

#### List Holdings
```http
GET /holdings
Authorization: Bearer <token>
```

**Query Parameters:**
- `name` (string, optional) - Filter by item name

**Response:**
```json
[
  {
    "name": "BTC",
    "cost_units": "USD",
    "total_in": 0.00001,
    "total_out": 0,
    "current_balance": 0.00001,
    "avg_cost_in": 70000,
    "total_value_in": 0.7,
    "total_value_out": 0
  }
]
```

#### Get Holding
```http
GET /holdings/{name}
Authorization: Bearer <token>
```

**Response:** Single holding object

**Errors:**
- `404` - Holding not found

### Portfolio

#### Portfolio Summary
```http
GET /portfolio/summary
Authorization: Bearer <token>
```

**Response:**
```json
{
  "total_transactions": 1,
  "total_items": 1,
  "total_in_value": 0.7,
  "total_out_value": 0,
  "current_portfolio_value": 0.7
}
```

#### Counterpart History
```http
GET /portfolio/counterpart/{id}/history
Authorization: Bearer <token>
```

**Response:**
```json
{
  "counterpart_id": "TEST",
  "total_transactions": 1,
  "transactions": [...]
}
```

### Export

#### Export Transactions
```http
GET /export/transactions
Authorization: Bearer <token>
```

**Response:** CSV file download

#### Export Holdings
```http
GET /export/holdings
Authorization: Bearer <token>
```

**Response:** CSV file download

## Data Models

### Transaction
| Field | Type | Description |
|-------|------|-------------|
| `id` | integer | Auto-assigned unique ID |
| `timestamp` | datetime | Transaction time (auto-set) |
| `name` | string | Item name |
| `cost` | number | Cost per unit |
| `qty` | number | Quantity |
| `cost_units` | string | Currency/unit type |
| `direction` | enum | `"in"` or `"out"` |
| `counterpart_id` | string | Source/Destination ID |
| `notes` | string | Optional notes |
| `total_value` | number | Calculated: cost × qty |

### User
| Field | Type | Description |
|-------|------|-------------|
| `id` | integer | User ID |
| `username` | string | Username |
| `is_active` | boolean | Account status |
| `created_at` | datetime | Registration time |

### Holding
| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Item name |
| `cost_units` | string | Currency |
| `total_in` | number | Total quantity in |
| `total_out` | number | Total quantity out |
| `current_balance` | number | Current quantity |
| `avg_cost_in` | number | Average cost |
| `total_value_in` | number | Total value in |
| `total_value_out` | number | Total value out |

## HTTP Status Codes

| Code | Meaning |
|------|---------|
| `200` | Success |
| `201` | Created |
| `204` | No Content (deleted) |
| `401` | Unauthorized |
| `403` | Forbidden |
| `404` | Not Found |
| `409` | Conflict |
| `422` | Validation Error |

## Rate Limits

Currently no rate limiting is implemented. For production use, consider adding rate limiting middleware.
