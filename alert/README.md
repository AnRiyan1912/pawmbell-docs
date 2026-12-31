# Paw Alert (`pawmble-alert`) — `:8085`

File ini **handoff mobile / AI Flutter** untuk Paw Alert. **Bukan** PAW KIND.

Lost / found hewan peliharaan. Reunite. Report sighting. Contact owner (telepon). Kind stray tetap di `:8084`.

| | |
|--|--|
| Base URL | `http://HOST:8085` |
| Prefix | `/api/v1` |
| Auth | `Authorization: Bearer <access_token>` (login **social** `:8080`) |
| Envelope | `{ "code", "status", "message", "data" }` |

Foto: upload social `POST /api/v1/uploads` dulu, kirim URL di `photos` / `photo_url`.

Chat finder–owner dan meetup **REST di service ini**. FE poll `GET .../messages?after_id=`. Call/WA tetap `GET /contact`. Share Good News: `GET /share` lalu FE buka sheet WA/IG/Feed.

**WebSocket ada di service lain, bukan di Alert.** Jangan sambung socket Alert (tidak ada).

| Kebutuhan | Service | Path |
|-----------|---------|------|
| Chat 1-1 match | Social `:8080` | `ws://HOST:8080/api/v1/ws/chat` — [social/README.md](../social/README.md) |
| PawTalk grup komunitas | Community `:8083` | `ws://HOST:8083/api/v1/ws/pawtalk` — [community/README.md](../community/README.md) |
| Lost/found finder–owner | **Alert `:8085`** | REST `/alerts/:id/chats` + poll messages + FCM — **tanpa WS** |

---

## Enum (exact lowercase)

| Field | Nilai |
|-------|--------|
| `kind` | `lost` · `found` |
| `status` | `active` · `reunited` |
| `species` | `cats` · `dogs` · `others` |
| Foto | 1–4 URL |
| Nearby | `lat`+`lng` wajib; `radius_km` default 5, max 50 |
| Chat `kind` | `text` · `photo` · `location` (server-set) |
| Meetup `status` | `pending` · `accepted` · `declined` · `rescheduled` · `cancelled` |

Nearby **tidak** mengembalikan `reunited`.

---

## Mapping Figma → API

| Layar | Call |
|-------|------|
| Paw Alert Home + Browse list | `GET /alerts/nearby?lat&lng&radius_km` |
| Full map pins | endpoint yang sama |
| Filter Lost / Found | `kind=lost` / `kind=found` |
| Report Lost Pet | `POST /alerts` `{ "kind": "lost", ... }` |
| Report Found Pet | `POST /alerts` `{ "kind": "found", ... }` |
| Alert Detail | `GET /alerts/:id` |
| Report Sighting | `POST /alerts/:id/sightings` |
| Contact Owner | `GET /alerts/:id/contact` → `phone` (`tel:` / `wa.me`) |
| Chat with Finder / Owner | `POST /alerts/:id/chats` lalu messages |
| Share location / foto di chat | `POST .../messages` `{ "latitude","longitude" }` atau `{ "photo_url" }` |
| Arrange meetup | `POST .../meetups` + accept/decline/reschedule/cancel |
| Share Good News | `GET /alerts/:id/share` (copy teks; FE yang buka WA/IG) |
| My Alerts | `GET /alerts/mine` |
| Edit Alert | `PUT /alerts/:id` (owner) |
| Delete | `DELETE /alerts/:id` (owner) |
| Mark as Reunited | `POST /alerts/:id/reunited` (owner) |

---

## UI di FE (bukan backend)

Kontrak API di atas **sudah lengkap** untuk seluruh alur Figma Alert. Backend **tidak** mengirim layout, copy tombol, atau sheet native. Kalau layar Figma belum rapi, kosong, atau beda dari mock — **FE yang atur**.

Yang FE miliki (contoh, tidak perlu endpoint baru):

| Gap di desain / app | Yang sudah ada di API | Kerja FE |
|---------------------|------------------------|----------|
| Chat bubble, toolbar foto/lokasi, empty thread | `messages.kind` = `text` · `photo` · `location` | Komponen chat; kirim field yang relevan |
| Modal invite / accept / decline meetup | meetup `status`: `pending` · `accepted` · `declined` · `rescheduled` · `cancelled` | Tampilkan modal + tombol sesuai status + siapa `proposed_by` |
| Share ke WA / IG / Feed | `GET /share` hanya `{ title, body, photo_url }` | Native share sheet / deep link; backend tidak post ke sosmed |
| Call vs chat | `GET /contact` vs `/chats` | Dua aksi di detail; jangan campur match social WS |
| Pin map, filter chip, empty nearby | `GET /nearby` + `distance_km` | Marker, radius UI, copy “tidak ada alert” |
| Notif in-app vs background | inbox REST + FCM `type` | Routing tap → detail / thread |
| Foto di form | URL dari social `/uploads` | Image picker + preview; backend hanya terima URL |

Jangan minta field UI (`button_label`, `icon`, `sheet_title`) ke Alert. Enum + payload cukup untuk state; visual mengikuti Figma / keputusan desain FE.

---

## Endpoints

| Method | Path |
|--------|------|
| POST | `/api/v1/alerts` |
| GET | `/api/v1/alerts/nearby?lat&lng&radius_km&kind=&species=` |
| GET | `/api/v1/alerts/mine` |
| GET | `/api/v1/alerts/:id` |
| PUT | `/api/v1/alerts/:id` |
| DELETE | `/api/v1/alerts/:id` |
| POST | `/api/v1/alerts/:id/sightings` |
| POST | `/api/v1/alerts/:id/reunited` |
| GET | `/api/v1/alerts/:id/contact` |
| GET | `/api/v1/alerts/:id/share` |
| POST | `/api/v1/alerts/:id/chats` |
| GET | `/api/v1/alerts/:id/chats` |
| GET | `/api/v1/alerts/:id/chats/:threadId` |
| GET | `/api/v1/alerts/:id/chats/:threadId/messages?after_id=&limit=` |
| POST | `/api/v1/alerts/:id/chats/:threadId/messages` |
| POST | `/api/v1/alerts/:id/chats/:threadId/meetups` |
| POST | `/api/v1/alerts/:id/chats/:threadId/meetups/:meetupId/accept` |
| POST | `/api/v1/alerts/:id/chats/:threadId/meetups/:meetupId/decline` |
| POST | `/api/v1/alerts/:id/chats/:threadId/meetups/:meetupId/reschedule` |
| POST | `/api/v1/alerts/:id/chats/:threadId/meetups/:meetupId/cancel` |
| GET | `/api/v1/alerts/notifications` |
| POST | `/api/v1/alerts/notifications/read` |

Health: `GET /healthz`

---

## Create

`POST /api/v1/alerts`

```json
{
  "kind": "lost",
  "name": "Max",
  "species": "dogs",
  "description": "Golden retriever, kalung merah",
  "address": "Central Park, Jakarta",
  "latitude": -6.176,
  "longitude": 106.791,
  "photos": ["https://cdn.pawmble.id/uploads/max.jpg"],
  "pet_id": 12,
  "contact_phone": "6281234567890",
  "last_seen_at": "2026-12-29T09:30:00Z"
}
```

`kind` default `lost`. `pet_id` opsional (pet social milik user — tidak divalidasi ketat di MVP).  
**201** `{ "alert": { ... } }`. Tanpa foto → `400 photos is required`.

---

## Nearby

`GET /api/v1/alerts/nearby?lat=-6.2&lng=106.8&radius_km=5&kind=lost`

**200** `{ "count", "alerts": [ { ..., "distance_km", "is_owner", "reporter", "sighting_count" } ] }`

`phone` **tidak** ada di list nearby.  
`GET /alerts/:id` (detail) dan `GET /alerts/mine` menyertakan `phone` + `contact_phone` (isi `contact_phone` alert, fallback nomor akun social). Owner juga melihat nomor sendiri di sini. Finder tetap bisa `GET /contact`.

---

## Detail / sighting / reunited / contact

`GET /alerts/:id` → `{ "alert": { ..., "phone", "contact_phone", "is_owner", "reporter" }, "sightings": [] }`

`POST /alerts/:id/sightings`

```json
{ "body": "Kelihatan di taman jam 4", "photo_url": "https://...", "latitude": -6.177, "longitude": 106.79 }
```

Salah satu dari `body` / `photo_url` / koordinat wajib. **201** `{ "sighting" }`. Notif ke reporter.

`POST /alerts/:id/reunited` — **owner only**. Status `reunited`. Idempotent.

`GET /alerts/:id/contact` → `{ "alert_id", "owner", "phone" }`. FE: `tel:<phone>` atau `https://wa.me/<phone>`.

`PUT /alerts/:id` / `DELETE /alerts/:id` — owner. Reunited tidak bisa di-edit.

---

## Chat + meetup

Finder: `POST /alerts/:id/chats` (tanpa body) → `{ "thread" }` (idempotent).  
Owner buka chat dengan finder: `{ "peer_user_id": 2 }`.

`GET /alerts/:id/chats/:threadId/messages?after_id=0&limit=50` — delta seperti match chat.

`POST /alerts/:id/chats/:threadId/messages`

```json
{ "body": "Ketemu di taman", "photo_url": "https://...", "latitude": -6.177, "longitude": 106.79 }
```

`kind` di-set server: `photo` jika ada `photo_url`, `location` jika ada koordinat tanpa foto, else `text`. Teks wajib kalau ketiganya kosong.

Meetup:

```json
{ "meet_at": "2026-12-30T10:00:00Z", "address": "Taman Suropati", "latitude": -6.2, "longitude": 106.83, "note": "Pagar utara" }
```

`POST .../meetups` → `pending`. Lawan: `accept` / `decline`. Siapa pun peserta: `cancel`. `reschedule` body sama seperti create, status `rescheduled`. Thread.view `meetup` = meetup terbaru.

`GET /alerts/:id/share` → `{ "title", "body", "photo_url" }` untuk modal Share Good News. FE yang buka WA/IG/Feed.

Tidak ada WebSocket di `pawmble-alert`. Poll `after_id` + FCM `alert_message` / `alert_meetup`.  
WS live chat: social `/api/v1/ws/chat` (match) dan community `/api/v1/ws/pawtalk` (grup). Jangan pakai keduanya untuk thread Alert.

---

## Notifications

Tipe: `alert_sighting` · `alert_reunited` · `alert_message` · `alert_meetup` · `alert_meetup_update`.  
Inbox REST + FCM social (`type`, `alert_id`, kadang `thread_id` / `meetup_id`).

---

## Errors

| HTTP | message |
|------|---------|
| 400 | `name is required`, `invalid kind`, `invalid species`, `invalid coordinates`, `photos is required`, `lat and lng are required`, `body, photo_url, or coordinates is required`, `alert already reunited` |
| 401 | `invalid or expired access token` |
| 403 | `forbidden` |
| 404 | `alert not found` |

---

## Checklist Flutter / AI

1. Base URL Alert `:8085`. Jangan campur `/alerts` ke Kind `:8084`.
2. Envelope sama.
3. Home + map **satu** nearby. Filter `kind`.
4. Contact = `GET /contact` + tel/WA. Chat in-app = `/chats` + `/messages` (bukan match social).
5. Meetup = REST status; UI Figma (modal invite/accept) di FE.
6. Reunited hanya owner. Nearby tidak menampilkan reunited.
7. Upload hanya social `/uploads`.
8. Tidak ada WS di Alert. Poll `after_id` + FCM. WS match = social `/ws/chat`; WS grup = community `/ws/pawtalk`. Jangan campur ke thread Alert.
9. Layout / modal / share sheet / empty state = FE. Lihat **UI di FE**. Jangan tambah endpoint hanya untuk rapiin Figma.
