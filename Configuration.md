# Configuration

Portfolio Manager supports flexible configuration through multiple sources.

## Configuration Priority

Configuration values are loaded in this priority (highest to lowest):

1. **Command Line Arguments**
2. **Environment Variables**
3. **Config File** (`config.ini`)
4. **Default Values**

## Command Line Arguments

```bash
python main.py --help
```

| Argument | Description | Example |
|----------|-------------|---------|
| `--host` | Server bind address | `--host 127.0.0.1` |
| `--port` | Server port | `--port 9000` |
| `--user` | Default admin username | `--user admin` |
| `--password` | Default admin password | `--password secret123` |
| `--version` | Show version info | `--version` |

### Examples

```bash
# Basic usage
python main.py

# Custom host and port
python main.py --host 0.0.0.0 --port 8080

# With credentials
python main.py --user myadmin --password mypass

# Combined
python main.py --host 127.0.0.1 --port 9000 --user admin --password secret
```

## Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `PORTFOLIO_MANAGER_HOST` | Server bind address | `0.0.0.0` |
| `PORTFOLIO_MANAGER_PORT` | Server port | `8000` |
| `PORTFOLIO_MANAGER_USER` | Default admin username | (none) |
| `PORTFOLIO_MANAGER_PASSWORD` | Default admin password | (none) |

### Examples

```bash
# Set single variable
PORTFOLIO_MANAGER_PORT=8080 python main.py

# Multiple variables
PORTFOLIO_MANAGER_HOST=127.0.0.1 PORTFOLIO_MANAGER_PORT=9000 python main.py

# Export for session
export PORTFOLIO_MANAGER_HOST=0.0.0.0
export PORTFOLIO_MANAGER_PORT=8000
python main.py
```

## Config File (config.ini)

The `config.ini` file is created automatically on first run.

### Sections

#### [DEFAULT]
```ini
[DEFAULT]
app_name = Portfolio Manager
version = 1.0.0    # Not used by API (comes from __init__.py)
debug = false      # Not implemented
```

**Note:** The `version` and `debug` settings are defined but not used by the application. The actual API version comes from `__init__.py`.

#### [database]
```ini
[database]
type = csv              # Options: csv, sqlite, postgresql
data_dir = data
auto_backup = true
backup_count = 10
```

#### [initial_portfolio]
```ini
[initial_portfolio]
enabled = false
transactions_csv =
auto_load_on_start = false
clear_existing_on_load = false
```

#### [auth]
```ini
[auth]
enabled = true
token_expire_minutes = 30
secret_key = change-me-in-production-use-secure-random-string
algorithm = HS256
```

#### [api]
```ini
[api]
host = 0.0.0.0
port = 8000
reload = false
cors_origins = *
username =              # Optional: default admin username
password =              # Optional: default admin password
```

#### [logging]
```ini
[logging]
level = INFO                    # DEBUG, INFO, WARNING, ERROR, CRITICAL
format = %(asctime)s - %(name)s - %(levelname)s - %(message)s
file = logs/portfolio_manager.log
max_bytes = 10485760           # 10MB
backup_count = 5
```

#### [portfolios]
```ini
[portfolios]
# Multi-portfolio configuration
# Format: portfolio_name = comma-separated list of allowed users
# Admin has access to all portfolios automatically
# Empty portfolio name "" is the default portfolio (accessible by all users)

# Named portfolio "default" - only specified users can access
default = admin, testuser

# Custom portfolios
warehouse = admin, manager, operator
sales = admin, sales1, sales2
```

**Portfolio Access Rules:**

1. **Admin** has access to **all portfolios** automatically
2. **User's own portfolio** (named after username) - automatic access, no config needed
3. **Named portfolios** in `[portfolios]` section - only listed users can access
4. **Empty string "" portfolio** (true default) - accessible by all users when no `X-Portfolio` header is provided

**Important Clarifications:**

| Portfolio | Data File | How to Access | Who Can Access |
|-----------|-----------|---------------|----------------|
| Empty `""` | `data/transactions.csv` | No header | All users |
| Named "default" | `data/default/transactions.csv` | `X-Portfolio: default` | Configured users only |
| User's own | `data/{username}/transactions.csv` | `X-Portfolio: {username}` | That user only |
| Custom | `data/{name}/transactions.csv` | `X-Portfolio: {name}` | Configured users |

**Example - New User Access:**

When `user_test` registers, they can immediately use their own portfolio:

```bash
# Register new user
curl -X POST http://localhost:8000/auth/register \
  -d '{"username": "user_test", "password": "secret123"}'

# Login
curl -X POST http://localhost:8000/auth/login \
  -d "username=user_test&password=secret123"

# Use own portfolio - works immediately, no config change needed!
curl -H "Authorization: Bearer $TOKEN" \
  -H "X-Portfolio: user_test" \
  "http://localhost:8000/holdings"
```

## Configuration Examples

### Development Setup

```bash
# .env file
PORTFOLIO_MANAGER_HOST=127.0.0.1
PORTFOLIO_MANAGER_PORT=8000

# Run
python main.py --reload
```

### Production Setup

```ini
# config.ini
[api]
host = 0.0.0.0
port = 8000
reload = false
cors_origins = https://yourdomain.com

[auth]
secret_key = your-256-bit-secret-key-here

[logging]
level = WARNING
```

### Docker Setup

```bash
docker run -e PORTFOLIO_MANAGER_HOST=0.0.0.0 \
           -e PORTFOLIO_MANAGER_PORT=8000 \
           -p 8000:8000 \
           portfolio-manager
```

## Security Best Practices

1. **Change default secret key** in production
2. **Use strong passwords** for admin accounts
3. **Restrict CORS origins** in production
4. **Disable reload** in production (`reload = false`)
5. **Use HTTPS** behind a reverse proxy
6. **Don't commit sensitive config** to version control

## Validation

The application validates configuration on startup:

- Port must be a valid integer (1-65535)
- Host must be a valid IP or hostname
- Secret key should be changed from default
- Log level must be one of: DEBUG, INFO, WARNING, ERROR, CRITICAL
