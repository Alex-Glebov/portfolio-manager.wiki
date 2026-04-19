# Changelog

All notable changes to Portfolio Manager.

## [0.2.0] - 2026-04-20

### Added
- **Multi-portfolio support** - Multiple isolated portfolios with access control
- **X-Portfolio header** - Specify portfolio in API requests
- **Portfolio access control** via `config.ini` `[portfolios]` section
- **User's own portfolio** - Automatic access to portfolio named after username
- **Admin portfolio access** - Admin can access all portfolios automatically
- **Portfolio data isolation** - Separate CSV files per portfolio in `data/{portfolio}/`
- **Portfolio-specific exports** - Export filenames include portfolio identifier

### Technical Details
- `helper_csv.py`: Added portfolio parameter to all database operations
- `config_handler.py`: Added `get_portfolios_config()`, `check_portfolio_access()`, `get_user_portfolios()`
- `main.py`: Added `get_portfolio()` dependency for all protected endpoints
- Data structure: `data/{portfolio}/transactions.csv` for per-portfolio storage

### Access Rules
1. Admin has access to all portfolios
2. User automatically has access to own portfolio (named after username)
3. Named portfolios controlled by `[portfolios]` config section
4. Empty string "" is the default portfolio (accessible by all)

### API Changes
- All protected endpoints accept optional `X-Portfolio` header
- No header = default portfolio ("")
- `X-Portfolio: {name}` = specific portfolio

## [0.1.2] - 2026-04-19

### Added
- Command line argument support (`--host`, `--port`, `--user`, `--password`)
- Environment variable configuration (`PORTFOLIO_MANAGER_HOST`, `PORTFOLIO_MANAGER_PORT`, etc.)
- Configuration priority: CLI > Env > Config file > Defaults
- Version compatibility range (`__min_version__`, `__max_version__`)
- `--version` flag showing supported range
- Password length handling for bcrypt 72-byte limit

### Fixed
- Configparser interpolation error with logging format strings
- Bcrypt 5.0 compatibility issue (downgraded to 3.2.2)
- Import error for direct script execution
- Reload loop from data/logs file writes (reload disabled by default)
- `_read_csv` export from helper_database abstraction layer

### Changed
- Use `RawConfigParser` instead of `ConfigParser` to handle `%` in logging format
- Centralized version in `__init__.py`
- Updated README with configuration documentation

## [0.1.1] - 2026-04-19

### Added
- JWT authentication with OAuth2
- User registration and login
- Password hashing with bcrypt
- Transaction CRUD operations
- Holdings calculation
- Portfolio summary endpoints
- CSV export functionality
- Initial portfolio loading from CSV
- Automatic CSV backups
- Configuration file support (config.ini)
- Comprehensive logging

### Fixed
- Import structure for standalone application
- Database abstraction layer

## [0.1.0] - 2026-04-16

### Added
- Initial release
- FastAPI application structure
- CSV database persistence
- Basic transaction model
- User model
- File-based storage
- Backup system

---

## Version Compatibility

| Test Suite | API Min | API Max |
|------------|---------|---------|
| 0.2.0      | 0.2.0   | 0.3.0   |
| 0.1.0      | 0.1.0   | 0.2.0   |

## Migration Guide

### 0.1.1 to 0.1.2

1. Update bcrypt:
   ```bash
   pip uninstall bcrypt
   pip install 'bcrypt<4.0'
   ```

2. New configuration options available:
   - Environment variables
   - Command line arguments

3. No breaking changes to API

### 0.1.0 to 0.1.1

1. Added authentication - update clients to handle JWT tokens
2. Database schema may need migration (CSV format unchanged)
3. New required config in `config.ini`:
   ```ini
   [auth]
   secret_key = change-me-in-production
   ```

## Deprecated Features

None currently.

## Planned Features

- [ ] SQLite/PostgreSQL database backend
- [ ] User roles and permissions
- [ ] Transaction batch imports
- [ ] Reporting endpoints with charts
- [ ] Webhook notifications
- [ ] Database migrations
