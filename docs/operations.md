# Operations

## Services

Our Docker Compose stack consists of two services. The app service runs our Albania and Kosovo quiz using FastAPI and Uvicorn. It handles user requests and allows players to save and view their scores. The db service runs PostgreSQL and stores the players' names and scores.

## Data persistence

The database stores its data in /var/lib/postgresql/data, which is mounted to the named volume db-data. When we run docker compose down, the containers and network are removed, but the named volume remains. When we run docker compose up -d, the database uses the same volume, so previously saved scores are still available.

## Password configuration

The database password comes from the local .env file through the POSTGRES_PASSWORD variable. Docker Compose passes it to PostgreSQL and includes it in the application's DATABASE_URL. The .env file is excluded by .gitignore and .dockerignore. The committed .env.example provides a placeholder so new users know which variable to configure.

