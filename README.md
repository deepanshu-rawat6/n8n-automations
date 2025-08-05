# n8n Docker Setup

A Docker Compose setup for running n8n (workflow automation platform) with PostgreSQL database.

## Quick Start

1. Create a `.env` file with the required environment variables:
```bash
POSTGRES_USER=postgres
POSTGRES_PASSWORD=your_postgres_password
POSTGRES_DB=n8n
POSTGRES_NON_ROOT_USER=n8n_user
POSTGRES_NON_ROOT_PASSWORD=your_n8n_password
```

2. Start the services:
```bash
docker compose up -d
```

3. Access n8n at `http://localhost:5678`

## Services

- **n8n**: Workflow automation platform (port 5678)
- **PostgreSQL**: Database backend with automatic user setup
- **Persistent Storage**: Data volumes for both n8n and PostgreSQL

## Features

- PostgreSQL 17 with health checks
- Automatic database user creation via init script
- Persistent data storage
- n8n auto-updater workflow included

## Workflows

The `workflows/` directory contains:
- `n8n-updater.json`: Automated Docker update workflow for n8n

## License

See [LICENSE](LICENSE) file for details.