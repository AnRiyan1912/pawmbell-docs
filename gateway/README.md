# Gateway (`pawmble-gateway`) — `:8082`

QRIS payment via Midtrans / DOKU. **Mobile biasanya tidak hit service ini** — create payment dari commerce checkout.

Base URL: `http://HOST:8082`

Envelope REST: `{ "code": "200", "status": "SUCCESS", "message": "...", "data": {} }`. Tanpa payload → `data` `{}`.

---

## Providers

| Provider | Create | Callback URL (dashboard PG) |
|----------|--------|-----------------------------|
| Midtrans | Core API charge `payment_type=qris` | `POST /callbacks/payments/midtrans` |
| DOKU | Checkout `payment_method_types=["QRIS"]` | `POST /callbacks/payments/doku` |
| Mock | local / QA | `POST /callbacks/payments/mock` |

Mode: `PROVIDER_MODE=mock|midtrans|doku` (lihat `.env.example`).

---

## Flow

```
Commerce checkout
    │
    ▼
Gateway create QRIS (internal token)
    │
    ▼
Mobile tampilkan qr_image_url
    │
    ▼
PG webhook → Gateway verify signature
    │
    ▼
Gateway → Commerce mark-paid (amount match)
```

Mark-paid ke commerce hanya jika:

- signature valid  
- event idempotent (`provider_event_id` unik)  
- `amount_idr` **persis** sama dengan `order.total_idr`  
- order masih `pending_payment`  

---

## Internal

Commerce memanggil create payment dengan service token (bukan JWT user).

Callbacks PG publik di path `/callbacks/payments/...` — diverifikasi HMAC/signature provider.

---

## Health

- `GET /healthz`
- `GET /healthz/readiness`

---

## Env (ops)

```env
PROVIDER_MODE=mock
COMMERCE_BASE_URL=http://HOST:8081
COMMERCE_SERVICE_TOKEN=...
# Midtrans / DOKU keys — lihat pawmble-gateway/.env.example
```
