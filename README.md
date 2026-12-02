# Record Label Database

A web app for managing a record label's catalog, with all data access built on SQL Server.

![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-3.1-000000?logo=flask&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-T--SQL-CC2927)
![JavaScript](https://img.shields.io/badge/JavaScript-frontend-F7DF1E?logo=javascript&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

![The dashboard](docs/dashboard.png)

<sub>The dashboard, running against SQL Server 2022 with the sample data loaded.</sub>

## About

The app manages labels, employees, songs, contributors and collaborations, with a dashboard on top. The database
design does the heavy lifting: the API calls stored procedures, and views and triggers keep the data consistent.
University project, 2025.

![Entity-relationship diagram](database_images/RecordLabel_Diagram.png)

## Features

- A 14-table relational schema, with views and triggers.
- Stored procedures behind most of the API.
- A Flask app with 9 blueprints and 41 routes.
- A dashboard and one page per entity, in plain HTML, CSS and JavaScript.
- One-command setup and seeding through the API.

![The songs page](docs/songs.png)

<sub>The songs page: each column can be filtered, and every row is managed through stored procedures.</sub>

## How it works

```mermaid
flowchart LR
    B[Browser] --> F[Flask app]
    F -- pyodbc --> P[Stored procedures]
    P --> T[(14 tables)]
    V[Views and triggers] --- T
```

| Part | Location |
|---|---|
| Schema | `backend/database/ddl.sql` |
| Views, triggers, seed data | `backend/database/views.sql`, `triggers.sql`, `insert_data.sql` |
| Stored procedures, one file per entity | `backend/database/stored_procedures/` |
| API and page routes | `backend/` |
| Frontend | `frontend/` |
| Entity-relationship and relational models | `database_images/` |

## Getting started

### Prerequisites

- A SQL Server instance the app can reach, with an empty database
- Docker, or Python 3.11 with Microsoft ODBC Driver 17 for SQL Server

### Configure

```bash
cp .env-sample.txt .env
```

| Variable | Value |
|---|---|
| `DB_CONN_STRING` | the SQL Server address |
| `DB_NAME`, `DB_USER`, `DB_PASSWORD` | the database and its login |
| `HOST`, `PORT` | `0.0.0.0` and `5000` with Docker |

### Run

```bash
docker-compose up --build     # app on http://localhost:5000
./reset_database.sh           # creates the schema and loads the sample data
```

Without Docker: `pip install -r requirements.txt`, then `python -m backend.main` from the repository root.

## Known limitations

- The Dockerfile is based on Debian 10, which is end of life, so the image may fail to build. The app runs on
  Debian 12 with ODBC Driver 17 (`python:3.11-slim-bookworm` and Microsoft's `debian/12` package repository).
- `reset_database.sh` always calls port 5000.
