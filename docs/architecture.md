# Architecture

## Application Tiers

The Albania and Kosovo Quiz application uses a two-tier architecture.

### 1. Application Tier

The application tier runs the FastAPI web application using Uvicorn. It handles user requests, displays the quiz pages, receives submitted scores, and communicates with the database. Quiz answers are processed using JavaScript in the browser.

### 2. Database Tier

The database tier uses PostgreSQL to store quiz data, including player names and scores. It provides persistent storage through a Docker named volume.

## Communication

Users access the application through their web browser at port 8080.

Docker Compose connects the application and database services through an internal network. The application communicates with PostgreSQL using the `DATABASE_URL` environment variable and the database service name `db` on port 5432.

## Architecture Diagram

```text
        User
         |
         | HTTP (port 8080)
         v
   +-------------+
   |  Browser    |
   +-------------+
         |
         v
   +-------------+
   | Application |
   | FastAPI     |
   | Uvicorn     |
   +-------------+
         |
         | PostgreSQL
         | port 5432
         v
   +-------------+
   | PostgreSQL  |
   | Database    |
   +-------------+
         |
         v
   +-------------+
   | db-data     |
   | Volume      |
   +-------------+
```