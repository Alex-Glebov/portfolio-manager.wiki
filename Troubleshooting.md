# Troubleshooting

Common issues and solutions.

## Installation Issues

### bcrypt Compatibility Error

**Error:**
```
TypeError: password cannot be longer than 72 bytes
```

**Solution:**
```bash
pip uninstall bcrypt
pip install 'bcrypt<4.0'
```

### Module Not Found

**Error:**
```
ModuleNotFoundError: No module named 'fastapi'
```

**Solution:**
```bash
# Ensure virtual environment is activated
source venv/bin/activate  # Linux/Mac
# or: venv\Scripts\activate  # Windows

# Reinstall dependencies
pip install -r requirements.txt
```

## Runtime Issues

### Port Already in Use

**Error:**
```
ERROR: [Errno 98] Address already in use
```

**Solution:**
```bash
# Find and kill process
lsof -i :8000
kill -9 <PID>

# Or use different port
python main.py --port 8080
```

### Permission Denied

**Error:**
```
PermissionError: [Errno 13] Permission denied
```

**Solution:**
```bash
# Don't use sudo
# Use virtual environment instead
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

## Configuration Issues

### Config File Not Found

**Symptom:** Application creates new config.ini on every run

**Solution:**
```bash
# Check working directory
pwd

# Should be in portfolio-manager directory
ls config.ini

# Run from correct directory
cd /path/to/portfolio-manager
python main.py
```

### Environment Variables Not Working

**Symptom:** Env vars not being picked up

**Check:**
```bash
# Verify variable is set
echo $PORTFOLIO_MANAGER_PORT

# Export properly
export PORTFOLIO_MANAGER_PORT=8080

# Run with explicit env
PORTFOLIO_MANAGER_PORT=8080 python main.py
```

## Authentication Issues

### Login Fails

**Error:**
```json
{"detail": "Incorrect username or password"}
```

**Solutions:**
1. Check credentials
2. Verify user exists in `data/users.csv`
3. Default credentials: `admin` / `admin`

### Token Expired

**Error:**
```json
{"detail": "Could not validate credentials"}
```

**Solution:**
```bash
# Get new token
curl -X POST "http://localhost:8000/auth/login" \
  -d "username=admin" \
  -d "password=admin"
```

### Cannot Register User

**Error:**
```json
{"detail": "Username 'xxx' already exists"}
```

**Solution:**
- Choose different username, or
- Delete user from `data/users.csv` (careful!)

## Database Issues

### CSV File Corrupted

**Symptom:** Application crashes on startup

**Solution:**
```bash
# Backup corrupted files
cp data/transactions.csv data/transactions.csv.bak
cp data/users.csv data/users.csv.bak

# Restore from backup
cp data/backups/transactions_<timestamp>.csv data/transactions.csv
```

### Data Directory Missing

**Symptom:**
```
FileNotFoundError: [Errno 2] No such file or directory: 'data/...'
```

**Solution:**
```bash
# Create directories
mkdir -p data/backups
mkdir -p logs

# Restart application
python main.py
```

## API Issues

### 422 Validation Error

**Error:**
```json
{
  "detail": [
    {
      "loc": ["body", "field"],
      "msg": "field required",
      "type": "value_error.missing"
    }
  ]
}
```

**Solution:**
- Check required fields in request body
- Ensure Content-Type is `application/json`
- Verify field types (string, number, etc.)

### 404 Not Found

**Error:**
```json
{"detail": "Transaction not found"}
```

**Solution:**
- Verify ID exists: `GET /transactions`
- Check URL spelling
- Remember: IDs are sequential integers

### CORS Errors

**Error (browser console):**
```
Access to fetch at 'http://...' from origin 'http://...' has been blocked by CORS policy
```

**Solution:**
```ini
# config.ini
[api]
cors_origins = http://localhost:3000,https://yourdomain.com
```

## Performance Issues

### Slow Response Times

**Symptom:** API takes long to respond

**Causes:**
1. Large CSV files
2. Too many backup files
3. Debug logging enabled

**Solutions:**
```bash
# Clean old backups
rm data/backups/*.csv

# Reduce log level
# config.ini
[logging]
level = WARNING
```

### Memory Issues

**Symptom:** High memory usage

**Solution:**
```bash
# Reduce file handler backlog
# config.ini
[logging]
backup_count = 2

# Disable reload in production
[api]
reload = false
```

## Logging Issues

### Log File Not Created

**Symptom:** No log file in `logs/`

**Solution:**
```bash
# Create logs directory manually
mkdir -p logs

# Check config.ini
[logging]
file = logs/portfolio_manager.log
```

### Too Much Log Output

**Solution:**
```ini
# config.ini
[logging]
level = WARNING  # Instead of DEBUG
```

## Testing Issues

### Tests Fail with Connection Error

**Error:**
```
Connection refused
```

**Solution:**
```bash
# Start API first
cd portfolio-manager
python main.py

# In another terminal
cd portfolio-manager-tests
pytest -v
```

### Tests Fail with Version Mismatch

**Error:**
```
AssertionError: assert '0.1.2' == '1.0.0'
```

**Solution:**
Update test expectations or API version.

## Debug Mode

### Enable Debug Logging

```ini
# config.ini
[DEFAULT]
debug = true

[logging]
level = DEBUG
```

### Check Logs

```bash
# Real-time log viewing
tail -f logs/portfolio_manager.log

# Search for errors
grep ERROR logs/portfolio_manager.log
```

## Still Having Issues?

1. Check logs: `logs/portfolio_manager.log`
2. Verify version compatibility
3. Ensure clean working directory
4. Try fresh virtual environment
5. Check GitHub issues for similar problems
