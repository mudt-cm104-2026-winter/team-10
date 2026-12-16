# Architecture

## Application tier

The app service runs our FastAPI application using Uvicorn.
It displays the quiz, receives submitted scores and retrieves
saved scores from the database.

## Database tier

The db service runs PostgreSQL. It stores players' names
and scores in a persistent named volume called db-data.

## Communication

The browser communicates with the app through host port
8080, which maps to container port 8000.

The app communicates with PostgreSQL through the Docker
Compose network using the service name db and port 5432.
The database port is not published to the host.

## Architecture diagram

```mermaid
flowchart TD
    A[Browser] -->|HTTP port 8080| B[App - FastAPI port 8000]
    B -->|Psycopg - port 5432| C[DB - PostgreSQL]
    C --- D[(Named volume: db-data)]
```