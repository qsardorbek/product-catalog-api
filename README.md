# Product Catalog API

An async REST API for a product catalogue: accounts with JWT authentication, categories, products and file uploads.

## Stack

Python 3.11 · FastAPI · SQLAlchemy (async) · Alembic · PostgreSQL · Uvicorn · Docker · pre-commit

## API (prefix `/api/v1`)

- `account/`: registration, login (JWT), delete
- `category/`: add, update, get, delete
- `product/`: add products
- `file/upload/`: upload a file

## Run with Docker

```bash
docker compose up --build
```

On start, `script.sh` applies Alembic migrations if the database is behind, then starts Uvicorn. The API is on <http://localhost:5000/docs> and PostgreSQL is on `localhost:5429`.

Settings use the `PIT_` environment prefix (see `src/conf/settings.py`).
