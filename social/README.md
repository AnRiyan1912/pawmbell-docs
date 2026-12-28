# Social (`backend-app`) — `:8080`

Auth JWT, seller, partnership, media upload (Cloudflare R2), matching, **pet feed**, & chat realtime.

Feed (foto/video, comment + gambar/video, recommend): [feed.md](./feed.md).

Base URL: `http://HOST:8080`  
Prefix API: `/api/v1`

Envelope REST: `{ "code": "200", "status": "SUCCESS", "message": "...", "data": {} }`. Tanpa payload → `data` `{}`. Error: `status` = `ERROR`.

---

## Auth

Mobile login/signup di social. Access token dipakai juga ke commerce & community.

```http
Authorization: Bearer <access_token>
```

---

## Seller

Seller register tetap di social DB. Produk market hanya bisa dibuat jika seller **approved**.

### Apply

`POST /api/v1/sellers` · Auth: Bearer

```json
{
  "shop_name": "Paw Shop Menteng",
  "address": "Jl. Contoh 1, Jakarta",
  "phone": "081234567890"
}
```

**201**

```json
{
  "status": 201,
  "seller": {
    "id": 1,
    "user_id": 42,
    "shop_name": "Paw Shop Menteng",
    "address": "...",
    "phone": "...",
    "status": "pending"
  }
}
```

Status: `pending` | `approved` | `rejected`  
**409** jika sudah pernah apply.

### Status saya

`GET /api/v1/sellers/me` → `{ "seller": { ..., "status": "approved" } }`

### Admin approve (internal)

`POST /api/v1/internal/sellers/:userId/decision`  
Header: `X-Internal-Token`

```json
{ "status": "approved" }
```

---

## Partnership

Dipakai community: hanya user partnership yang boleh create community.

```http
POST /api/v1/internal/users/:userId/partnership
X-Internal-Token: ...
```

```json
{ "is_partnership": true }
```

`GET /api/v1/internal/users/:userId/partnership` · introspect juga mengembalikan `is_partnership`.

---

## Media upload (Cloudflare R2)

```http
POST /api/v1/uploads
Authorization: Bearer <access_token>
Content-Type: multipart/form-data

file: <JPEG/PNG/WEBP atau MP4/WEBM/MOV, max 50MB>
```

```json
{ "status": 201, "url": "https://cdn.example.com/uploads/<uuid>.jpg" }
```

Pakai URL ini di community (`cover_url`, post media) / commerce (`photo_url`).  
Profile/pet/feed/chat tetap bisa multipart langsung ke endpoint masing-masing (semua file ke R2).

Env ops:

```env
R2_ACCOUNT_ID=
R2_ACCESS_KEY_ID=
R2_SECRET_ACCESS_KEY=
R2_BUCKET=
R2_PUBLIC_BASE_URL=https://cdn.example.com
```

---

Group chat komunitas (PawTalk New Group / Group Info / Media-Links-Docs) ada di community: [community/README.md](../community/README.md) §6, WebSocket `ws://HOST:8083/api/v1/ws/pawtalk`. Endpoint di bawah ini **hanya** 1-1 match.

## Chat realtime (WebSocket) + local storage

### Connect

```
ws://HOST:8080/api/v1/ws/chat?access_token=<access_jwt>
```

On connect: `{ "type": "hello", "user_id": N }`  
Keepalive: client `{"type":"ping"}` → server `{"type":"pong"}`.

### Client → server

| type | fields | effect |
|------|--------|--------|
| `send_text` | `match_id`, `body`, optional `client_msg_id` | Persist + broadcast `message` |
| `mark_read` | `match_id` | Mark peer read + broadcast `read` |
| `ping` | — | `pong` |

### Server → client

| type | meaning |
|------|---------|
| `message` | Pesan baru (`match_id`, `message`, optional `client_msg_id`) |
| `read` | `reader_user_id`, `read_at` |
| `error` | `code` + `message_text` |
| `hello` / `pong` | Session / keepalive |

Foto chat: REST `POST /api/v1/matches/:id/messages/image` (tetap di-broadcast ke WS).

### REST chat (tetap ada)

| Method | Path | Notes |
|--------|------|--------|
| GET | `/matches/:id/messages` | History / delta sync (`after_id`, `limit`) |
| POST | `/matches/:id/messages` | Kirim teks (juga fan-out WS) |
| POST | `/matches/:id/messages/image` | Multipart `image`, max 1 MB |
| POST | `/matches/:id/read` | Mark read |
| GET | `/pets/:id/conversations` | List PawTalk |
| GET | `/conversations/unread` | Badge unread |
| POST | `/conversations/delete` | Soft-delete chat per pet |

### Mobile local-first

1. Persist setiap event `message` (dan response REST) ke local DB by `id`.  
2. Buka chat dari lokal dulu — jangan full fetch tiap kali.  
3. Reinstall / clear cache:  
   `GET /api/v1/matches/:id/messages?after_id=<max_local_id>&limit=200`  
   (tanpa `after_id` = full backfill).  
4. Lalu sambung WebSocket untuk live updates.

---

## Push FCM

Social yang mengirim FCM. Community hanya memanggil internal push.

Env:

```env
FIREBASE_CREDENTIALS_FILE=./firebase-service-account.json
```

File itu **service account** dari Firebase console, bukan `google-services.json` Flutter. Letakkan di folder `backend-app` (gitignored). Kosong = API tetap jalan, push tidak terkirim.

Token device: `POST /api/v1/devices`. Community background: `POST /api/v1/internal/push` + `X-Internal-Token`. Detail community: [community/notifications-fcm.md](../community/notifications-fcm.md).

---

## Health

- `GET /healthz`
- `GET /healthz/readiness`

---

## Quick map

- `POST /api/v1/sellers` · `GET /api/v1/sellers/me`
- `POST /api/v1/uploads`
- Pet feed: [feed.md](./feed.md) — `GET/POST /pets/:id/feed`, comments (foto/video), recommend
- `GET /api/v1/ws/chat` (WebSocket)
- `GET|POST /api/v1/matches/:id/messages`
- Internal: introspect, partnership, seller decision, `POST /api/v1/internal/push` (FCM untuk community)
- Ads / Gold: `GET /entitlements` · `POST /entitlements/gold` (stub IAP, `{ "days": 30 }`) · `POST /ads/reward` `{ "pet_id" }` extra swipes + cooldown. `swipe_quota` candidates/swipe/likes: `plan`, `unlimited`, `bonus_remaining`. Gold = unlimited swipe. Extra swipe dari iklan masuk `bonus_remaining` per pet.
