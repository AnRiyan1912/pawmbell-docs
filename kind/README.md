# Paw Kind (`pawmble-kind`) — `:8084`

File ini **handoff mobile / AI Flutter** untuk Paw Kind. Kirim file ini ke tim mobile.

Lapor hewan liar / butuh bantuan di sekitar user. **Bukan** pet match, **bukan** community. Satu user, banyak report. Foto wajib.

| | |
|--|--|
| Base URL | `http://HOST:8084` · prod `https://api-kind.pawmble.id` (atau sesuai deploy) |
| Prefix | `/api/v1` |
| Auth | `Authorization: Bearer <access_token>` (token login **social** `:8080` — Kind tidak punya login) |
| Envelope | `{ "code", "status", "message", "data" }` — sama semua service |

Schema sendiri `pawmble_kind`. Users (`reporter` / `user` / `actor`) dibaca read-only dari social DB.

Foto: **tidak ada upload di Kind**. `POST http://HOST:8080/api/v1/uploads` (social) → URL → kirim di `photos` / `photo_url`.

401 `invalid or expired access token` → re-login. Jangan invent endpoint di luar tabel di bawah.

---

## Envelope

HTTP status tetap di header. Body selalu:

```json
{
  "code": "200",
  "status": "SUCCESS",
  "message": "Success",
  "data": {}
}
```

Error: `{ "code": "401", "status": "ERROR", "message": "...", "data": {} }`.

---

## Rules (string exact, lowercase)

| Field | Nilai |
|-------|--------|
| `species` | `cats` · `dogs` · `others` |
| `status` | `needs_help` · `food_given` · `recently_seen` |
| Foto | 1–4 URL |
| Nearby | `lat`+`lng` wajib; `radius_km` default 5, max 50 |
| Help | Idempotent (satu user satu report) |
| Like | Toggle via POST/DELETE |

Lainnya → `400`.

Paw Hero = `hero.report_count` + `hero.help_count` di `GET /strays/mine` (**bukan** tabel/rank API terpisah).

---

## Mapping layar Figma → API

| Layar | Call |
|-------|------|
| Home feed list | `GET /strays/nearby?lat&lng&radius_km` |
| Explore map pins | **endpoint yang sama**; pin = `latitude`/`longitude` |
| Filter species | query `species=` |
| Add Report | upload foto social → `POST /strays` |
| Detail | `GET /strays/:id` |
| Help | `POST /strays/:id/help` (idempotent) |
| Like / unlike | `POST` / `DELETE /strays/:id/like` |
| Comments & Updates | `POST /strays/:id/updates` + comments |
| My Contributions / Paw Hero | `GET /strays/mine` |
| Inbox Kind | `GET /strays/notifications` |

---

## Endpoints

| Method | Path | Notes |
|--------|------|--------|
| POST | `/api/v1/strays` | Add Report |
| GET | `/api/v1/strays/nearby?lat&lng&radius_km&species=` | Home feed + pin map |
| GET | `/api/v1/strays/:id` | Detail + `updates` |
| POST | `/api/v1/strays/:id/help` | Help (idempotent) |
| POST | `/api/v1/strays/:id/like` | Like |
| DELETE | `/api/v1/strays/:id/like` | Unlike |
| POST | `/api/v1/strays/:id/updates` | Timeline status/caption/foto |
| GET | `/api/v1/strays/:id/comments` | Komentar |
| POST | `/api/v1/strays/:id/comments` | `{ "body" }` |
| GET | `/api/v1/strays/mine` | My Contributions + hero |
| GET | `/api/v1/strays/notifications?limit=&before_id=` | Inbox Kind |
| POST | `/api/v1/strays/notifications/read` | `{ "ids" }` atau `{}` semua |

Health (tanpa auth): `GET /healthz` · `GET /healthz/readiness`

---

## Add report

`POST /api/v1/strays`

Wajib: `name`, `species`, `status`, `latitude`, `longitude`, `photos` (1–4 URL).

```json
{
  "name": "Mochi",
  "species": "cats",
  "status": "needs_help",
  "description": "Ginger cat near the park",
  "address": "Jl. Margonda Raya",
  "latitude": -6.367,
  "longitude": 106.832,
  "photos": ["https://cdn.pawmble.id/uploads/m.jpg"]
}
```

**201** `data.report` — `ReportView` (`photos`, `reporter`, `helped`, `liked`, counts).

Tanpa foto → `400 photos is required`. Koordinat invalid → `400 invalid coordinates`.

---

## Nearby

`GET /api/v1/strays/nearby?lat=-6.367&lng=106.832&radius_km=5&species=cats`

**200** `data`:

```json
{
  "count": 1,
  "reports": [
    {
      "id": 1,
      "reporter_id": 23,
      "name": "Mochi",
      "species": "cats",
      "status": "needs_help",
      "description": "...",
      "address": "Jl. Margonda Raya",
      "latitude": -6.367,
      "longitude": 106.832,
      "photos": ["https://cdn.pawmble.id/uploads/m.jpg"],
      "help_count": 0,
      "like_count": 0,
      "comment_count": 0,
      "created_at": "2026-12-28T16:00:00Z",
      "updated_at": "2026-12-28T16:00:00Z",
      "distance_km": 0.18,
      "helped": false,
      "liked": false,
      "reporter": {
        "user_id": 23,
        "full_name": "Bimo",
        "profile_picture_url": "https://..."
      }
    }
  ]
}
```

Map Explore memakai endpoint yang sama. Tanpa `lat`/`lng` → `400 lat and lng are required`.

---

## Detail / help / like / update

`GET /api/v1/strays/:id` → `{ "report": { ...ReportView }, "updates": [] }`

`updates[]`: `id`, `report_id`, `user_id`, `status`, `body`, `photo_url`, `created_at`, `user` (preview).

`POST /api/v1/strays/:id/help` → `{ "report" }` (`helped: true`). User yang sama tekan lagi = tetap sukses, tidak double-count.

`POST /api/v1/strays/:id/like` · `DELETE /api/v1/strays/:id/like` → `{ "report" }` (`liked`, `like_count`).

`POST /api/v1/strays/:id/updates`

```json
{ "status": "food_given", "body": "Fed this morning", "photo_url": "https://..." }
```

Minimal satu dari `status` / `body` / `photo_url`. Kalau `status` dikirim, **status report ikut berubah**. **201** `{ "update": { ... } }`

---

## Comments

`GET /api/v1/strays/:id/comments` → `{ "comments": [ { ..., "user": { ... } } ] }`

`POST /api/v1/strays/:id/comments` body `{ "body": "..." }` → **201** `{ "comment": { ... } }`

---

## Contributions

`GET /api/v1/strays/mine`

```json
{
  "reports": [ ],
  "helps": [ ],
  "hero": { "report_count": 2, "help_count": 5 }
}
```

`reports` = yang user lapor. `helps` = yang user sudah Help.

---

## Notifications

Tipe: `stray_help` · `stray_comment` · `stray_update` (ke **reporter**, bukan actor sendiri).

`GET /api/v1/strays/notifications?limit=20&before_id=` → `{ "notifications": [...], "unread_count": 3 }`

Item: `id`, `user_id`, `actor_user_id`, `report_id`, `type`, `read_at`, `created_at`, `actor`, `report`.

`POST /api/v1/strays/notifications/read` `{ "ids": [1,2] }` atau `{}` / `ids` kosong = tandai semua.

Inbox REST. FCM lewat social (title/body + `type`, `report_id`).

---

## Errors

| HTTP | message |
|------|---------|
| 400 | `name is required`, `invalid species`, `invalid status`, `invalid coordinates`, `photos is required`, `too many photos`, `lat and lng are required`, `body is required`, `body, status, or photo_url is required` |
| 401 | `invalid or expired access token` |
| 404 | `report not found` |

---

## Checklist Flutter / AI

1. Base URL Kind `:8084` — jangan campur path `/strays` ke `:8080`.
2. Parser envelope yang sudah ada (`code` / `status` / `message` / `data`).
3. Nearby + map **satu** endpoint; report wajib foto URL + GPS.
4. Help = POST sekali; UI `helped` dari response.
5. Upload hanya social `POST /api/v1/uploads`.
6. Tidak ada login Kind. Tidak ada rank Paw Hero terpisah.
