# Portfolio Manager Wiki

Welcome to the Portfolio Manager wiki! This is the central documentation hub for the Portfolio Manager API.

## Quick Links

- [[Installation]] - Setup and installation guide
- [[Configuration]] - Configuration options and environment variables
- [[API Reference]] - API endpoints and usage
- [[Examples]] - Common usage examples
- [[Architecture]] - System architecture and design
- [[Troubleshooting]] - Common issues and solutions
- [[Changelog]] - Version history and changes

## About

Portfolio Manager is a resource accumulation and warehouse portfolio management system built with FastAPI, featuring:

- CSV database persistence with automatic backups
- JWT authentication with OAuth2
- Real-time portfolio holdings calculation
- Transaction-based resource tracking
- Flexible configuration (CLI args, env vars, config file)

## Current Version

**Version:** `0.2.0`  
**Compatibility:** `0.2.0` - `0.3.0`

## Features

- **Multi-Portfolio Support** - Multiple isolated portfolios with access control
- **CSV Database** - Persistent storage with automatic backups  
- **JWT Authentication** - Secure login with OAuth2
- **Real-time Holdings** - Portfolio calculations and summaries
- **Flexible Configuration** - CLI args, env vars, or config file

## Getting Started

1. Clone the repository
2. Install dependencies: `pip install -r requirements.txt`
3. Configure settings in `config.ini` (optional)
4. Run: `python main.py`
5. Access API docs at `http://localhost:8000/docs`

## Support

For issues and feature requests, please use the GitHub issue tracker.
