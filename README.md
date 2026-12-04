# Payment Server

QR payment backend for self-service devices (kiosks, vending machines, terminals), built with Django REST Framework.

A device asks the server to create a payment, shows the returned QR code to the customer, and polls the status. The payment provider confirms the result through a webhook, and the server moves the payment from `pending` to `paid` or `failed`.

![Python](https://img.shields.io/badge/Python-3.12-0D1117?style=flat-square&logo=python)
![Django](https://img.shields.io/badge/Django-6.0-0D1117?style=flat-square&logo=django)
![DRF](https://img.shields.io/badge/Django_REST_Framework-3.16-0D1117?style=flat-square&logo=django)

## How it works

```text
Device                     Payment Server                  Provider
  │  POST /payments/create      │                               │
  │ ───────────────────────────>│  create_payment()             │
  │                             │ ─────────────────────────────>│
  │   { payment_id, qr_data }   │   { payment_id, qr_data }     │
  │ <───────────────────────────│ <─────────────────────────────│
  │                             │                               │
  │  shows QR to the customer   │      POST /payments/webhook   │
  │                             │ <─────────────────────────────│
  │                             │  status → paid / failed       │
  │  GET /payments/status?id=…  │                               │
  │ ───────────────────────────>│                               │
  │   { status: "paid" }        │                               │
  │ <───────────────────────────│                               │
```

The provider is isolated behind one class, `payments/provider.py`. The current `MockPaymentProvider` generates a payment ID and a QR link locally, so the whole flow runs without a real payment system. A real provider plugs in by implementing the same two methods: `create_payment()` and `validate_webhook()`.

## API

| Method | Endpoint | Body / query | Response |
| :--- | :--- | :--- | :--- |
| `POST` | `/payments/create` | `{"amount": 500, "currency": "KGS", "device_id": "kiosk-01"}` | `201` `{"payment_id", "qr_data"}` |
| `GET` | `/payments/status?id=<payment_id>` | — | `200` `{"status": "pending" \| "paid" \| "failed"}`, `400` without `id`, `404` if not found |
| `POST` | `/payments/webhook` | `{"payment_id": "…", "status": "paid" \| "failed"}` | `200` `{"ok": true}` |

`amount` is an integer in minor units and must be at least 1. Currency defaults to `KGS` in the model.

## Data model

- **Payment**: amount, currency, device ID, provider payment ID (unique), QR data, status, created and updated timestamps.
- **Device**: name, device ID, API key, active flag. Registered in the admin panel and prepared for device authentication.

## Run locally

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r req.txt
python manage.py migrate
python manage.py createsuperuser   # optional, for /admin/
python manage.py runserver
```

Try the full flow:

```bash
curl -s -X POST localhost:8000/payments/create \
  -H "Content-Type: application/json" \
  -d '{"amount": 500, "currency": "KGS", "device_id": "kiosk-01"}'
# {"payment_id":"55bdcf2d9136","qr_data":"https://pay.mock/55bdcf2d9136"}

curl -s "localhost:8000/payments/status?id=55bdcf2d9136"
# {"status":"pending"}

curl -s -X POST localhost:8000/payments/webhook \
  -H "Content-Type: application/json" \
  -d '{"payment_id": "55bdcf2d9136", "status": "paid"}'
# {"ok":true}
```

## Project structure

```text
backend/            Django project: settings, root URLs, WSGI/ASGI
payments/
  models.py         Payment and Device
  provider.py       Payment provider interface (mock implementation)
  serializers.py    Request validation
  views.py          create / status / webhook endpoints
  urls.py
manage.py
req.txt             Pinned dependencies
```

## Status and roadmap

This is an MVP: the payment flow works end to end against the mock provider.

- [ ] Connect a real payment provider and verify webhook signatures in `validate_webhook()`
- [ ] Authenticate devices by `Device.api_key` on `/create` and `/status`
- [ ] Move `SECRET_KEY`, `DEBUG` and `ALLOWED_HOSTS` to environment variables
- [ ] PostgreSQL instead of SQLite for production
- [ ] API tests for the payment state transitions

## Author

Atambek Abdisalamov · [GitHub](https://github.com/Atambek07)
