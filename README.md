# Loja Flask API

REST API built with Python and Flask to manage a store's products, customers, orders and order items, with JWT authentication, Swagger documentation and a natural-language endpoint that uses the Anthropic API (Claude) to work with the store data.

> **Status:** work in progress. The migration from SQLite to PostgreSQL is not finished on `main`, so the app may not start from a fresh clone yet. The AWS EC2 instance that used to host the API was shut down in November 2026, so there is no public address.

## Tech stack

- **Python 3.11**
- **Flask** and **flask-smorest** (blueprints and automatic OpenAPI/Swagger docs)
- **Flask-JWT-Extended** (JWT authentication)
- **bcrypt** (password hashing)
- **marshmallow** (validation and serialization)
- **PostgreSQL** with **psycopg2**
- **Anthropic API** (tool use loop)
- **Gunicorn** (production WSGI server)

## Project structure

| Path | Purpose |
|---|---|
| `app.py` | Entry point, calls `create_app()` |
| `app/__init__.py` | Application factory: configuration, JWT, CORS and blueprints |
| `app/routes/` | One module per resource |
| `app/models/loja_db.py` | Database access layer |
| `app/models/schema.py` | PostgreSQL connection and table creation |
| `app/schemas/` | marshmallow schemas |
| `app/services/` | AI agent and the tools it can call |

## Configuration

The app needs a PostgreSQL server and these environment variables:

```env
JWT_SECRET_KEY=replace_with_a_long_random_value
DB_HOST=localhost
DB_PORT=5432
DB_USER=your_user
DB_NAME=your_database
DB_PASSWORD=your_password
ANTHROPIC_API_KEY=your_key   # only needed for /perguntar
```

Install the dependencies with:

```bash
pip install -r requirements.txt psycopg2-binary
```

There is no public sign-up route: creating customers requires a token, so the first user has to be inserted directly in the database layer.

## Endpoints

Route and field names are in Portuguese (`produtos` = products, `cliente` = customer, `pedidos` = orders, `itensPedidos` = order items, `perguntar` = ask).

| Method | Route | Description | Auth |
|---|---|---|---|
| POST | `/login` | Get a JWT | No |
| GET | `/produtos`, `/produtos/<id>` | List or get products | No |
| POST, PUT, DELETE | `/produtos`, `/produtos/<id>` | Create, update or delete products | Yes |
| GET | `/cliente`, `/cliente/<id>` | List or get customers | No |
| POST, PUT, DELETE | `/cliente`, `/cliente/<id>` | Create, update or delete customers | Yes |
| GET | `/pedidos`, `/pedidos/<id>` | List or get orders | No |
| POST, PUT, DELETE | `/pedidos`, `/pedidos/<id>` | Create, update or delete orders | Yes |
| GET | `/itensPedidos`, `/itensPedidos/<id>` | List or get order items | No |
| POST, PUT, DELETE | `/itensPedidos`, `/itensPedidos/<id>` | Create, update or delete order items | Yes |
| POST | `/perguntar` | Ask a question in natural language | Yes |

Send the token as `Authorization: Bearer <token>`. When the app is running, the Swagger UI is available at `/docs`.

## The `/perguntar` endpoint

It receives a question and runs an agent loop in which the model can call two tools: search products by name, and create an order (updating the stock).

```json
{ "pergunta": "Do you have any coffee?" }
```

## Past deployment

The API ran on AWS EC2 behind Gunicorn, managed by systemd, with automatic deploys on every push through GitHub Actions (`.github/workflows/deploy.yml`). That server no longer exists.

## Author

[Higor Cardoso Alves de Faria](https://github.com/Higor-Car)
