# Architecture

System architecture and design of Portfolio Manager.

## Overview

Portfolio Manager follows a layered architecture with clear separation of concerns:

```
┌─────────────────────────────────────────────────────────┐
│                    Client Layer                          │
│         (Web Browser, curl, Python scripts)              │
├─────────────────────────────────────────────────────────┤
│                    API Layer                             │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐     │
│  │   FastAPI   │  │    CORS     │  │    Auth     │     │
│  │   Routes    │  │ Middleware  │  │ Middleware  │     │
│  └─────────────┘  └─────────────┘  └─────────────┘     │
├─────────────────────────────────────────────────────────┤
│                   Service Layer                          │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐     │
│  │  Transaction│  │   Holding   │  │    User     │     │
│  │   Service   │  │   Service   │  │   Service   │     │
│  └─────────────┘  └─────────────┘  └─────────────┘     │
├─────────────────────────────────────────────────────────┤
│               Data Access Layer                          │
│  ┌─────────────────────────────────────────────────┐   │
│  │            helper_database.py                    │   │
│  │         (Database Abstraction)                 │   │
│  ├─────────────────────────────────────────────────┤   │
│  │            helper_csv.py                         │   │
│  │         (CSV Implementation)                    │   │
│  └─────────────────────────────────────────────────┘   │
├─────────────────────────────────────────────────────────┤
│                   Data Layer                             │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐     │
│  │transactions │  │   users     │  │  backups/   │     │
│  │   .csv      │  │   .csv      │  │             │     │
│  └─────────────┘  └─────────────┘  └─────────────┘     │
└─────────────────────────────────────────────────────────┘
```

## Components

### 1. Client Layer

Any HTTP client that can make requests:
- Web browsers (via Swagger UI at `/docs`)
- curl commands
- Python requests/httpx
- Custom applications

### 2. API Layer

**File:** `main.py`

Responsibilities:
- HTTP request/response handling
- Routing
- Input validation (Pydantic models)
- Authentication middleware integration
- CORS configuration

### 3. Service Layer

**Files:** `auth.py`, Business logic in `main.py`

Responsibilities:
- Business logic
- Authentication/authorization
- JWT token management
- Password hashing

### 4. Data Access Layer

**File:** `helper_database.py`

The abstraction layer that allows switching backends:

```python
# Currently:
from helper_csv import *

# Future - switch to SQL:
# from helper_sql import *
```

This pattern allows transparent migration without changing API code.

**File:** `helper_csv.py`

CSV-specific implementation:
- File I/O operations
- CSV parsing/writing
- Automatic backups
- Data validation

### 5. Data Layer

Simple CSV files:
- `data/transactions.csv` - Transaction records
- `data/users.csv` - User accounts
- `data/backups/` - Automatic backups

## Configuration Management

**File:** `config_handler.py`

Configuration priority:
1. Command line arguments
2. Environment variables
3. Config file (`config.ini`)
4. Default values

## Authentication Flow

```
┌─────────┐     ┌──────────┐     ┌──────────┐     ┌─────────┐
│  Client │────▶│  Login   │────▶│  Verify  │────▶│  Token  │
│         │     │  Endpoint│     │ Password │     │ Created │
└─────────┘     └──────────┘     └──────────┘     └────┬────┘
     │                                                  │
     │         ┌──────────┐     ┌──────────┐          │
     │         │  Token   │◀────│  Validate│◀──────────┘
     │         │  Required│     │  Token   │
     │         │  Endpoint│     └──────────┘
     │         └────┬─────┘
     │              │
     │         ┌────┴────┐
     │         │ Process │
     │         │ Request │
     │         └────┬────┘
     │              │
     └──────────────┘
        Response
```

1. Client logs in with username/password
2. Server verifies password against hash
3. Server generates JWT token
4. Client includes token in Authorization header
5. Server validates token on each request

## Transaction Processing

```
┌─────────────┐
│   Request   │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  Validate   │
│    Input    │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  Calculate  │
│total_value  │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│   Create    │
│  Backup     │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│ Write to    │
│    CSV      │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│   Return    │
│  Response   │
└─────────────┘
```

## Database Abstraction Pattern

The abstraction allows switching storage backends:

```python
# helper_database.py
from helper_csv import (
    init_transactions,
    get_all_transactions,
    create_transaction,
    # ... etc
)

# Future SQL backend:
# from helper_sql import (
#     init_transactions,
#     get_all_transactions,
#     create_transaction,
#     # ... etc
# )
```

All API code imports from `helper_database`, not directly from `helper_csv`.

## File Structure

```
portfolio-manager/
├── main.py                  # FastAPI application
│   ├── Routes (endpoints)
│   ├── CORS middleware
│   └── Uvicorn server
│
├── auth.py                  # Authentication
│   ├── JWT token handling
│   ├── Password hashing
│   └── User management
│
├── config_handler.py        # Configuration
│   ├── Config file parsing
│   ├── Environment variables
│   └── Logging setup
│
├── helper_database.py       # Data abstraction
│   └── Re-exports from backend
│
├── helper_csv.py            # CSV backend
│   ├── File operations
│   ├── Backup management
│   └── CSV parsing/writing
│
├── __init__.py              # Package info
│   ├── __version__
│   ├── __min_version__
│   └── __max_version__
│
└── config.ini               # User configuration
```

## Design Principles

1. **Separation of Concerns**: Each file has a single responsibility
2. **Abstraction**: Database layer can be swapped
3. **Configuration Flexibility**: CLI, env vars, config file
4. **Stateless**: No server-side session state
5. **File-based**: Simple CSV storage for easy inspection

## Security Design

- JWT tokens for authentication (stateless)
- bcrypt for password hashing
- CORS middleware for cross-origin control
- Input validation via Pydantic models
- Configurable secret key

## Scalability Considerations

Current limitations:
- File-based storage (CSV)
- Single instance
- No horizontal scaling

Future improvements:
- SQL backend (SQLite/PostgreSQL)
- Connection pooling
- Caching layer
- Async database operations
