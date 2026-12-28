# Commerce (`pawmble-commerce`) — `:8081`

Paw Nearby (places), Paw Market (products), cart, wishlist, checkout & orders.

Base URL: `http://HOST:8081`  
Prefix API: `/api/v1`  
Auth: `Authorization: Bearer <access_token>` (introspect ke social)

Envelope REST: `{ "code": "200", "status": "SUCCESS", "message": "...", "data": {} }`. Tanpa payload → `data` `{}`.

---

## 1. Paw Nearby — Places

Prefix: `/api/v1/places`

### Categories

`pet_shop` · `pet_friendly` · `park` · `cafe` · `boarding` · `hotel` · `adoption`

### Nearby

`GET /api/v1/places/nearby?lat=-6.2&lng=106.8&radius_km=5&category=cafe&q=paw&min_rating=4`

| Query | Required | Notes |
|-------|----------|-------|
| `lat`, `lng` | yes | WGS84 |
| `radius_km` | no | default `5`, max `50` |
| `category` | no | filter |
| `q` | no | search name/address |
| `min_rating` | no | default `0` |

Response: `{ "count", "places": [{ ...place, "distance_km": 1.2 }] }`  
Hanya place `status=approved`.

### Submit place

`POST /api/v1/places`

```json
{
  "category": "cafe",
  "name": "Paw Cafe",
  "address": "Jakarta",
  "description": "Pet friendly",
  "latitude": -6.2,
  "longitude": 106.8,
  "facilities": "wifi, outdoor",
  "pet_policy": "dogs ok",
  "photo_url": "https://...",
  "phone": "+6281234567890",
  "whatsapp": "6281234567890",
  "maps_url": "https://maps.google.com/?q=-6.2,106.8"
}
```

Status awal: `pending` (butuh admin decide). Upload foto dulu ke social `/uploads` jika perlu.

`whatsapp` / `phone` opsional (E.164 tanpa `+` atau dengan `+`). FE Contact / Booking Figma: `https://wa.me/<whatsapp>?text=...`.  
`maps_url` opsional; kosong → FE compose Google/Apple Maps dari `latitude`/`longitude`. Tidak ada tabel booking.

### Detail / favorite / review / report

| Method | Path | Body |
|--------|------|------|
| GET | `/places/:id` | — → `{ place, reviews }` |
| GET | `/places/favorites` | — |
| POST | `/places/:id/favorite` | — |
| DELETE | `/places/:id/favorite` | — |
| POST | `/places/:id/reviews` | `{ "rating": 1-5, "body": "..." }` |
| POST | `/places/:id/reports` | `{ "reason": "..." }` |
| POST | `/places/:id/decision` | `{ "status": "approved\|rejected" }` admin only |

---

## 2. Paw Market — Products

Prefix: `/api/v1/products`

### Categories

`food` · `accessories` · `toys` · `health` · `supplies`

### List catalog

`GET /api/v1/products?category=food&q=kibble&min_rating=0&min_price=0&max_price=0`

### Create product (seller approved)

`POST /api/v1/products`

```json
{
  "category": "food",
  "name": "Dog Kibble 1kg",
  "description": "...",
  "photo_url": "https://...",
  "variants": [
    { "sku": "KIB-1", "label": "1kg", "price_idr": 75000, "stock": 20 }
  ]
}
```

Harga **integer IDR**. Server menolak seller belum approved.

### Detail / seller / stock / review

| Method | Path | Notes |
|--------|------|-------|
| GET | `/products/:id` | `{ product, reviews }` |
| GET | `/products/seller/mine` | produk seller login |
| PUT | `/variants/:variantId/stock` | `{ "stock": 10 }` owner only |
| POST | `/products/:id/reviews` | `{ "rating": 1-5, "body": "..." }` |

---

## 3. Cart & Wishlist

Redis-backed.

| Method | Path | Body |
|--------|------|------|
| GET | `/api/v1/cart` | → `{ items, subtotal_idr }` |
| POST | `/api/v1/cart` | `{ "variant_id": 9, "quantity": 2 }` qty 1–99 |
| DELETE | `/api/v1/cart/:variantId` | — |
| GET | `/api/v1/wishlist` | products |
| POST | `/api/v1/products/:id/wishlist` | — |
| DELETE | `/api/v1/products/:id/wishlist` | — |

Cart line: `price_idr`, `stock`, `seller_user_id`, `shop_name`, `line_total_idr`.

**Rule checkout:** satu order = **satu seller**. Campur toko → error.

---

## 4. Checkout & Orders

### Checkout

`POST /api/v1/orders/checkout`

```json
{
  "idempotency_key": "unique-client-uuid",
  "shipping_address": "Jl. ...",
  "shipping_method": "JNE REG",
  "shipping_idr": 15000,
  "total_idr": 165000
}
```

| Field | Notes |
|-------|--------|
| `idempotency_key` | wajib, unik per attempt; retry aman |
| `shipping_idr` | ≥ 0 |
| `total_idr` | opsional; jika dikirim **harus sama** dengan subtotal server + shipping (anti price forge) |

**201** (baru)

```json
{
  "status": 201,
  "order": {
    "id": 12,
    "order_number": "PMABCDEF123456",
    "status": "pending_payment",
    "subtotal_idr": 150000,
    "shipping_idr": 15000,
    "total_idr": 165000,
    "items": []
  },
  "payment": {
    "provider": "midtrans",
    "payment_method": "qris",
    "payment_url": "https://...",
    "qr_image_url": "https://...",
    "provider_ref": "transaction-id",
    "acquirer": "gopay"
  }
}
```

### Mobile QRIS UX

1. Tampilkan `payment.qr_image_url` (atau `payment_url`) sebagai gambar QR.  
2. Poll `GET /orders/:id` sampai `paid` / `cancelled`.  
3. Jangan set status `paid` dari app — hanya gateway webhook.

Hold unpaid: default **30 menit** lalu stok dikembalikan (`pending_payment` → `cancelled`).

### Order status lifecycle

```
pending_payment ──(PG callback)──► paid ──► processing ──► shipped ──► completed
       │                              │           │
       └──────── cancel ──────────────┴───────────┘
```

| Method | Path | Body / notes |
|--------|------|----------------|
| GET | `/orders/` | orders buyer |
| GET | `/orders/:id` | buyer atau seller order |
| GET | `/orders/seller` | orders masuk seller |
| GET | `/orders/seller/summary` | `{ completed_orders, revenue_idr }` |
| PATCH | `/orders/:id/status` | `{ "status": "processing\|shipped\|completed\|cancelled", "tracking_code": "..." }` |

- Buyer boleh `cancelled` saat `pending_payment`.  
- Seller: `paid→processing→shipped→completed` (atau cancel di tahap awal).  
- `paid` **tidak** boleh di-set dari mobile (`403`).

---

## Health

- `GET /healthz`
- `GET /healthz/readiness` (MySQL + Redis)

---

## Env (ops)

```env
SOCIAL_BASE_URL=http://HOST:8080
GATEWAY_BASE_URL=http://HOST:8082
INTERNAL_SERVICE_TOKEN=...
GATEWAY_SERVICE_TOKEN=...
ADMIN_USER_IDS=1,2
PAYMENT_HOLD_MINUTES=30
```

Lihat juga [gateway/README.md](../gateway/README.md).
