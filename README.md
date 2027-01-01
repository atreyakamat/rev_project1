# SeatMeUp

A ticket booking website. Customers find events, choose seats and get a QR ticket; admins run the events.

## What it does

**Customers**
- Browse events, pick seats on a map and book. Seats are held for a short time while you check out.
- Use promo codes and earn rewards.
- Get a PDF ticket with a QR code, by email if it's set up.

**Admins**
- Manage events, venues, seats, categories, add-ons and promo codes.
- Reschedule events, see bookings and analytics, and check tickets.

## Stack

Python 3, Flask, SQLAlchemy and MySQL, with web pages and a JSON API. Docker, Kubernetes files (`k8s/`) and a Jenkins pipeline are included.

## Run it

You need Python 3 and MySQL.

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
cp .env.example .env               # Windows: Copy-Item .env.example .env
```

1. Create a MySQL database called `seatmeup`.
2. Put your database details, `SECRET_KEY` and `JWT_SECRET_KEY` in `.env`. For local use, set `COOKIE_SECURE=false`.
3. Start it:

```bash
flask --app app run --debug        # http://127.0.0.1:5000
```

To send tickets by email, fill in the Gmail settings in `.env`.

### With Docker

```bash
docker compose up                  # http://localhost:8000
```

## Check the database connection

```bash
flask --app app shell
```

```python
from sqlalchemy import text
from app import db
with db.engine.connect() as connection:
    connection.execute(text("SELECT 1"))
```

An error usually means MySQL isn't running, the database doesn't exist, or the details in `.env` are wrong.

## How the code is laid out

| Folder | What it does |
|---|---|
| `Controller/` | Receives requests |
| `Services/` | Rules, such as prices, holds and tickets |
| `DAO/` | Reads and writes the database |
| `templates/` | Web pages |

## Documentation

- [Architecture](docs/ARCHITECTURE.md)
- [Database models](docs/SEATMEUP_MODELS.md)
- [Testing the API](docs/API_TESTING.md)
- [Test cases](docs/TEST_CASES.md)
- [Local setup with Netlify Dev](DEPLOYMENT.md)
