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
version = 0.1.2
debug = false
```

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
