# Turkish Football League (Süper Lig) Database - Group N

CMPE341 Database Design and Management project, Atılım University, 2026-2027 Fall.

**Group members:** Full Name 1, Full Name 2, Full Name 3, Full Name 4

## About
A PostgreSQL database and a web application for the Turkish Football League:
seasons, teams, stadiums, players, coaches, referees, matches and match events.
Club and stadium names are real; players, coaches, referees and results are
fictitious sample data.

## Requirements
- Docker and Docker Compose

## How to run
    git clone https://github.com/<account>/<repo-name>.git
    cd <repo-name>
    docker compose up

The database (tables and sample data) and the web app start automatically.

## Open the application
- Local: http://localhost:5000
- Server: http://<SERVER_IP>:5000

## Test accounts
| Role  | Username | Password   | Permissions                     |
|-------|----------|------------|---------------------------------|
| Admin | admin    | Admin123!  | View, insert, update, delete    |
| User  | fan      | User123!   | View only                       |

## Project files
- `01_schema.sql` - tables and constraints
- `02_data.sql` - sample data
- `03_queries.sql` - example queries
- `docker-compose.yml` - starts database and web app

## Technologies
PostgreSQL 16, Python Flask, Docker Compose
