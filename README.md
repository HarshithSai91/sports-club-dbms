# Sports Club Management System

A DBMS course project (CS432) at IIT Gandhinagar — a complete end-to-end sports club management system, built from the storage layer up through a REST API, ACID transactions, and distributed sharding.

## Features

- **Members, players, coaches, administrators** with role-based access
- **Facilities, bookings, equipment loans** with overlap/conflict triggers
- **Teams, events, attendance, complaints**
- **JWT authentication** with role-based decorators (`@login_required`, `@admin_required`)
- **Audit logging** to both DB table and log file
- **Custom B+ Tree storage engine** in pure Python
- **ACID transactions** with write-ahead log (WAL)
- **Distributed sharding** with a query router and migration script

## Modules

| # | Module | What's in it |
|---|--------|--------------|
| 01 | [`schema-design`](./01-schema-design) | ER diagram, `project_dump.sql`, table creation scripts |
| 02 | [`storage-engine`](./02-storage-engine) | Custom B+ Tree engine, brute-force comparison, performance report |
| 03 | [`rest-api`](./03-rest-api) | Flask + JWT REST API with audit logging |
| 04 | [`transactions-wal`](./04-transactions-wal) | ACID transaction manager with write-ahead log |
| 05 | [`acid-demo-server`](./05-acid-demo-server) | Live web UI demoing ACID properties; includes a Locust stress test |
| 06 | [`distributed-sharding`](./06-distributed-sharding) | Query router that splits data across multiple shards |

The numbering reflects the order in which concepts are introduced — each module builds on the previous one.

## Tech stack

- **Language:** Python 3
- **Web framework:** Flask
- **Production server:** Waitress
- **Auth:** PyJWT (HS256)
- **Database:** SQLite (with a custom B+ Tree engine in modules 02 and 04)
- **Load testing:** Locust (module 05)

## Setup

```bash
# 1. Clone and enter
git clone https://github.com/HarshithSai91/sports-club-dbms.git
cd sports-club-dbms

# 2. Install dependencies
pip install -r requirements.txt

# 3. Run the REST API (module 03)
cd 03-rest-api
python app.py
# → http://localhost:5000
# → UI at http://localhost:5000/ui

# 4. Run the ACID demo server (module 05)
cd ../05-acid-demo-server
python app.py
# → http://localhost:5001
```

## Default credentials

The `UserLogin` table is seeded in `03-rest-api/sql/core_tables.sql` for local testing only.

| Role  | Username           | Password    |
|-------|--------------------|-------------|
| admin | `admin_rakesh`     | `admin123`  |
| admin | `admin_pooja`      | `admin123`  |
| user  | `rahul_sharma`     | `user123`   |
| user  | `coach_arvind`     | `user123`   |

> ⚠️ These are sample credentials for evaluation. Do **not** deploy this code with these credentials in any real environment.

## Project layout

```
sports-club-dbms/
├── 01-schema-design/         # ER diagram + SQL dump
├── 02-storage-engine/        # B+ tree storage engine
├── 03-rest-api/              # Flask + JWT REST API
├── 04-transactions-wal/      # ACID + WAL
├── 05-acid-demo-server/      # ACID demo UI + Locust stress
├── 06-distributed-sharding/  # Query router + sharding
├── README.md
├── LICENSE
└── requirements.txt
```

## Notes

- Module 03's `app.py` is the entry point for the REST API. The blueprint-based structure under `routes/` keeps each resource isolated (`auth`, `members`, `players`, `coaches`, `teams`, `facilities`, `bookings`, `equipment`, `events`, `attendance`, `complaints`, `stats`, `admin`).
- Module 05 demos ACID in action via a simple UI — open it in two browser tabs to see transaction isolation behavior.
- Module 06 demonstrates query routing across shards; `tests/verify_sharding.py` exercises the router.
