
# Eco-back

Backend for EcoCommerce: Python REST & GraphQL API

## Setup

1. Create a virtual environment:
	```
	python -m venv venv
	```

2. Activate the environment and install dependencies:
	```
	pip install -r requirements.txt
	```

## Database Support

- PostgreSQL, SQLite, MongoDB supported.
- Configure your database in `.env` or a config file.

## Running the API

Start the server:
```
uvicorn main:app --reload
```

## REST & GraphQL

- REST endpoints via FastAPI.
- GraphQL endpoints via Graphene.

## Migrations

Use Alembic for SQL migrations:
```
alembic upgrade head
```

## Environment Variables

Store secrets and config in `.env`.


Project Setup

Python version required
How to create a virtual environment
How to install dependencies (pip install -r requirements.txt)
Database Support

Supported databases: PostgreSQL, SQLite, MongoDB
How to configure database connections (environment variables or config files)
API Features

REST API (FastAPI)
GraphQL API (Graphene)
Running the Server

Example command:
Environment Variables

How to use .env for secrets and configuration
Migrations

Alembic usage for SQL databases
Testing

How to run tests (if any)
Additional useful packages you might consider, depending on your needs:

passlib (secure password hashing, for authentication)
email-validator (validates email addresses)
python-jose (JWT authentication)
httpx (async HTTP client, for external API calls)
pytest (testing framework)
coverage (test coverage reporting)
loguru (advanced logging)
celery (background tasks, if needed)
requests (classic HTTP client, if you need sync calls)

pip install passlib email-validator python-jose httpx pytest coverage loguru celery requests


passlib (password hashing)
email-validator (email validation)
python-jose (JWT authentication)
httpx (async HTTP client)
pytest (testing)
coverage (test coverage)
loguru (logging)
celery (background tasks)
requests (sync HTTP client)

## API Documentation

- FastAPI automatically generates OpenAPI docs at `/docs` and `/redoc`.
- For enhanced docs, see [FastAPI OpenAPI utils](https://fastapi.tiangolo.com/advanced/openapi-custom/) or use `fastapi-contrib`.

## Rate Limiting

- Use `slowapi` for request rate limiting in FastAPI.
- Alternative: `fastapi-limiter` (uses Redis).

**Example install:**
```sh
pip install slowapi
```

## Security

- FastAPI’s built-in security utilities (`fastapi.security`)
- JWT authentication with `python-jose`
- Password hashing with `passlib`
- CSRF protection with `starlette-csrf`
- CORS middleware with `fastapi-cors` or built-in FastAPI CORS

**Example install:**
```sh
pip install starlette-csrf fastapi-cors
```

## Testing & Coverage

- Use `pytest` for testing
- Use `coverage` for test coverage

**Example install:**
```sh
pip install pytest coverage
```

## Logging & Background Tasks

- Use `loguru` for advanced logging
- Use `celery` for background tasks

**Example install:**
```sh
pip install loguru celery
```

## HTTP Clients

- Use `httpx` for async HTTP requests
- Use `requests` for sync HTTP requests

**Example install:**
```sh
pip install httpx requests
```

API Documentation:

FastAPI automatically generates OpenAPI docs at /docs and /redoc.
For enhanced docs, use fastapi.openapi.utils or fastapi-contrib.
Rate Limiting:

slowapi (recommended for FastAPI)
fastapi-limiter (alternative, uses Redis)
Security:

FastAPI’s built-in security utilities (fastapi.security)
python-jose (JWT, already installed)
passlib (password hashing, already installed)
starlette-csrf (CSRF protection)
fastapi-cors or built-in CORS middleware


pip install slowapi starlette-csrf fastapi-cors

Integration steps:

Use FastAPI’s built-in docs for API documentation.
Integrate slowapi for rate limiting.
Use FastAPI’s security utilities for OAuth2/JWT.
Add CSRF and CORS middleware for security.

## Security Checks & Pentesting

Automated security checks:

- `bandit`: Static code analysis for security issues
- `safety`: Checks dependencies for known vulnerabilities
- `pip-audit`: Audits Python environments for insecure packages

**Install:**

```sh
pip install bandit safety pip-audit
```

**Usage:**

- Run Bandit to scan your codebase:
	```sh
	bandit -r .
	```
- Run Safety to check dependencies:
	```sh
	safety check
	```
- Run pip-audit for package vulnerabilities:
	```sh
	pip-audit
	```

Pentesting & API security testing:

- Use OWASP ZAP, Burp Suite, or Postman for manual API pentesting
- Test for common vulnerabilities: SQL injection, XSS, CSRF, authentication flaws, rate limiting bypass, etc.
