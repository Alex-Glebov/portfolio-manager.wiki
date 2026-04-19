# Installation

## Requirements

- Python 3.10+
- pip (Python package manager)

## Quick Install

```bash
# Clone the repository
git clone <repository-url>
cd portfolio-manager

# Create virtual environment
python3 -m venv venv

# Activate virtual environment
source venv/bin/activate  # Linux/Mac
# or: venv\Scripts\activate  # Windows

# Install dependencies
pip install -r requirements.txt
```

## Dependencies

Main dependencies (from `requirements.txt`):

- `fastapi` - Web framework
- `uvicorn` - ASGI server
- `python-jose` - JWT tokens
- `passlib` - Password hashing
- `bcrypt` - Password hashing (version < 4.0)
- `pydantic` - Data validation

## Verify Installation

```bash
# Check version
python main.py --version

# Test configuration
python main.py --help

# Start server
python main.py
```

## Directory Structure After Install

```
portfolio-manager/
├── venv/                   # Virtual environment
├── data/                   # Created on first run
│   ├── transactions.csv
│   ├── users.csv
│   └── backups/
├── logs/                   # Created on first run
│   └── portfolio_manager.log
├── config.ini              # Created on first run
└── __pycache__/            # Python cache
```

## Development Install

For development with test suite:

```bash
# Install both projects side by side
git clone <portfolio-manager-url>
git clone <portfolio-manager-tests-url>

# Setup API
cd portfolio-manager
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# Setup tests (in new terminal)
cd ../portfolio-manager-tests
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

## Troubleshooting Installation

### bcrypt Issues

If you encounter bcrypt compatibility errors:

```bash
pip uninstall bcrypt
pip install 'bcrypt<4.0'
```

### Port Already in Use

If port 8000 is occupied:

```bash
# Use different port
python main.py --port 8080
# or
PORTFOLIO_MANAGER_PORT=8080 python main.py
```

### Permission Denied

If you get permission errors:

```bash
# Don't use sudo with pip
python3 -m pip install --user -r requirements.txt
# or use virtual environment (recommended)
```
