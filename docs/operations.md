# Operations

## Services

The application consists of two services managed by Docker Compose.

- **app:** Runs the Albania and Kosovo Quiz web application using FastAPI and Uvicorn. It provides the quiz pages and handles requests from users.
- **db:** Runs PostgreSQL and stores the quiz data, including saved player names and scores.

## Persistent Data

The PostgreSQL database stores its data in a named Docker volume called `db-data`.

The volume is mounted at `/var/lib/postgresql/data` inside the database container. This means database data survives when containers are stopped, removed, or recreated.

## Password Configuration

The database password is provided through the `POSTGRES_PASSWORD` environment variable.

The value is stored in a local `.env` file, which is excluded from Git using `.gitignore`. The `.env.example` file provides a template for configuring the password without exposing the actual password.

Both the application and database services use this environment variable to connect securely.