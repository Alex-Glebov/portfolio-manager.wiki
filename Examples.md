# Examples

Common usage examples for Portfolio Manager API.

## Setup

Set the base URL:

```bash
BASE_URL="http://localhost:8000"
```

## Authentication

### Login

```bash
# Login as admin
curl -X POST "$BASE_URL/auth/login" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=admin" \
  -d "password=admin"

# Save token
TOKEN=$(curl -s -X POST "$BASE_URL/auth/login" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=admin" \
  -d "password=admin" | jq -r '.access_token')

echo "Token: $TOKEN"
```

### Register New User

```bash
curl -X POST "$BASE_URL/auth/register" \
  -H "Content-Type: application/json" \
  -d '{
    "username": "warehouse_manager",
    "password": "secure_pass123"
  }'
```

## Inventory Management

### Add Inventory (Incoming)

```bash
# Add steel bars from supplier
curl -X POST "$BASE_URL/transactions" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{
    "name": "Steel Bars",
    "cost": 45.50,
    "qty": 100,
    "cost_units": "USD",
    "direction": "in",
    "counterpart_id": "SUPPLIER_001",
    "notes": "Initial stock - Order #1234"
  }'
```

### Remove Inventory (Outgoing)

```bash
# Sell steel bars to customer
curl -X POST "$BASE_URL/transactions" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{
    "name": "Steel Bars",
    "cost": 45.50,
    "qty": 20,
    "cost_units": "USD",
    "direction": "out",
    "counterpart_id": "CUSTOMER_ACME",
    "notes": "Sale to ACME Corp - Invoice #5678"
  }'
```

### Multiple Items

```bash
# Add copper wire
curl -X POST "$BASE_URL/transactions" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{
    "name": "Copper Wire",
    "cost": 12.30,
    "qty": 500,
    "cost_units": "USD",
    "direction": "in",
    "counterpart_id": "SUPPLIER_002",
    "notes": "Opening balance"
  }'

# Add aluminum sheets
curl -X POST "$BASE_URL/transactions" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{
    "name": "Aluminum Sheets",
    "cost": 85.00,
    "qty": 50,
    "cost_units": "USD",
    "direction": "in",
    "counterpart_id": "SUPPLIER_003",
    "notes": "Emergency order"
  }'
```

## Portfolio Queries

### Check All Holdings

```bash
curl -H "Authorization: Bearer $TOKEN" \
  "$BASE_URL/holdings"
```

**Response:**
```json
[
  {
    "name": "Steel Bars",
    "cost_units": "USD",
    "total_in": 100,
    "total_out": 20,
    "current_balance": 80,
    "avg_cost_in": 45.50,
    "total_value_in": 4550.00,
    "total_value_out": 910.00
  },
  {
    "name": "Copper Wire",
    "cost_units": "USD",
    "total_in": 500,
    "total_out": 0,
    "current_balance": 500,
    "avg_cost_in": 12.30,
    "total_value_in": 6150.00,
    "total_value_out": 0
  }
]
```

### Check Specific Holding

```bash
curl -H "Authorization: Bearer $TOKEN" \
  "$BASE_URL/holdings/Steel%20Bars"
```

### Filter Holdings by Name

```bash
curl -H "Authorization: Bearer $TOKEN" \
  "$BASE_URL/holdings?name=Steel"
```

## Transaction Management

### List All Transactions

```bash
curl -H "Authorization: Bearer $TOKEN" \
  "$BASE_URL/transactions"
```

### Filter Transactions

```bash
# By direction (in/out)
curl -H "Authorization: Bearer $TOKEN" \
  "$BASE_URL/transactions?direction=in"

# By name
curl -H "Authorization: Bearer $TOKEN" \
  "$BASE_URL/transactions?name=Steel%20Bars"

# By counterpart
curl -H "Authorization: Bearer $TOKEN" \
  "$BASE_URL/transactions?counterpart_id=SUPPLIER_001"
```

### Pagination

```bash
# Get first 10
curl -H "Authorization: Bearer $TOKEN" \
  "$BASE_URL/transactions?limit=10&skip=0"

# Get next 10
curl -H "Authorization: Bearer $TOKEN" \
  "$BASE_URL/transactions?limit=10&skip=10"
```

### Update Transaction

```bash
# Update notes on transaction #1
curl -X PUT "$BASE_URL/transactions/1" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{
    "notes": "Updated: Initial stock - Order #1234 - Received"
  }'
```

### Delete Transaction

```bash
curl -X DELETE "$BASE_URL/transactions/1" \
  -H "Authorization: Bearer $TOKEN"
```

## Portfolio Summary

### Get Overall Summary

```bash
curl -H "Authorization: Bearer $TOKEN" \
  "$BASE_URL/portfolio/summary"
```

**Response:**
```json
{
  "total_transactions": 5,
  "total_items": 3,
  "total_in_value": 14950.00,
  "total_out_value": 910.00,
  "current_portfolio_value": 14040.00
}
```

### Counterpart History

```bash
# View all transactions with a specific supplier
curl -H "Authorization: Bearer $TOKEN" \
  "$BASE_URL/portfolio/counterpart/SUPPLIER_001/history"
```

## Export

### Export Transactions to CSV

```bash
# Download transactions CSV
curl -H "Authorization: Bearer $TOKEN" \
  "$BASE_URL/export/transactions" \
  -o transactions_export.csv

# View first few lines
head transactions_export.csv
```

### Export Holdings to CSV

```bash
# Download holdings CSV
curl -H "Authorization: Bearer $TOKEN" \
  "$BASE_URL/export/holdings" \
  -o holdings_export.csv

cat holdings_export.csv
```

## Complete Workflow Example

```bash
#!/bin/bash

BASE_URL="http://localhost:8000"

# 1. Login
echo "Logging in..."
TOKEN=$(curl -s -X POST "$BASE_URL/auth/login" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=admin" \
  -d "password=admin" | jq -r '.access_token')

# 2. Add inventory
echo "Adding inventory..."
curl -s -X POST "$BASE_URL/transactions" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{
    "name": "Widget A",
    "cost": 10.00,
    "qty": 100,
    "cost_units": "USD",
    "direction": "in",
    "counterpart_id": "FACTORY_001",
    "notes": "Production run #001"
  }' | jq '.'

# 3. Check holdings
echo "Current holdings:"
curl -s -H "Authorization: Bearer $TOKEN" \
  "$BASE_URL/holdings" | jq '.'

# 4. Record sale
echo "Recording sale..."
curl -s -X POST "$BASE_URL/transactions" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{
    "name": "Widget A",
    "cost": 10.00,
    "qty": 25,
    "cost_units": "USD",
    "direction": "out",
    "counterpart_id": "CUSTOMER_XYZ",
    "notes": "Sale to XYZ Corp"
  }' | jq '.'

# 5. Check updated holdings
echo "Updated holdings:"
curl -s -H "Authorization: Bearer $TOKEN" \
  "$BASE_URL/holdings" | jq '.'

# 6. Get portfolio summary
echo "Portfolio summary:"
curl -s -H "Authorization: Bearer $TOKEN" \
  "$BASE_URL/portfolio/summary" | jq '.'
```

## Python Client Example

```python
import requests

BASE_URL = "http://localhost:8000"

# Login
response = requests.post(
    f"{BASE_URL}/auth/login",
    data={"username": "admin", "password": "admin"}
)
token = response.json()["access_token"]
headers = {"Authorization": f"Bearer {token}"}

# Add transaction
transaction = {
    "name": "Product X",
    "cost": 50.00,
    "qty": 10,
    "cost_units": "USD",
    "direction": "in",
    "counterpart_id": "VENDOR_123",
    "notes": "Restocking"
}
response = requests.post(
    f"{BASE_URL}/transactions",
    json=transaction,
    headers=headers
)
print(f"Created transaction: {response.json()['id']}")

# Get holdings
response = requests.get(f"{BASE_URL}/holdings", headers=headers)
for holding in response.json():
    print(f"{holding['name']}: {holding['current_balance']}")
```
