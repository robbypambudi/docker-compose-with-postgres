# Docker Compose With Postgres

A Docker Compose setup for running PostgreSQL database in a containerized environment.

## Prerequisites

- [Docker](https://www.docker.com/get-started) (version 20.10 or higher)
- [Docker Compose](https://docs.docker.com/compose/install/) (version 2.0 or higher)

## Quick Start

1. Clone this repository:
   ```bash
   git clone https://github.com/robbypambudi/docker-compose-with-postgres.git
   cd docker-compose-with-postgres
   ```

2. Start the PostgreSQL container:
   ```bash
   docker compose up -d
   ```

3. The PostgreSQL database will be running and accessible on:
   - **Host**: `localhost`
   - **Port**: `5432`
   - **Default Database**: `postgres`
   - **Default User**: `postgres`
   - **Default Password**: `postgres` (change this in production!)

## Configuration

### Environment Variables

You can customize the database configuration by creating a `.env` file in the project root:

```env
POSTGRES_USER=postgres
POSTGRES_PASSWORD=postgres
POSTGRES_DB=postgres
POSTGRES_PORT=5432
```

### Connection String

```
postgresql://postgres:postgres@localhost:5432/postgres
```

## Common Commands

### Start the database
```bash
docker-compose up -d
```

### Stop the database
```bash
docker-compose down
```

### View logs
```bash
docker-compose logs -f postgres
```

### Access PostgreSQL CLI (psql)
```bash
docker-compose exec postgres psql -U postgres -d postgres
```

### Stop and remove volumes (⚠️ This will delete all data)
```bash
docker-compose down -v
```

## Persistence

Database data is persisted in a Docker volume. To backup your data:

```bash
docker-compose exec postgres pg_dump -U postgres postgres > backup.sql
```

To restore from a backup:

```bash
docker-compose exec -T postgres psql -U postgres postgres < backup.sql
```

## Troubleshooting

### Port already in use
If port 5432 is already in use, modify the port mapping in `docker-compose.yml`:
```yaml
ports:
  - "5433:5432"  # Change 5433 to any available port
```

### Reset the database
To completely reset the database (⚠️ This will delete all data):
```bash
docker-compose down -v
docker-compose up -d
```

## License

MIT