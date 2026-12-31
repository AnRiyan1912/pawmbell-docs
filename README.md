# Pawmble Mobile Integration Guide

Dokumentasi integrasi mobile per service. Detail API ada di folder masing-masing. Paw Kind: [kind/README.md](./kind/README.md). Paw Alert: [alert/README.md](./alert/README.md). Handoff FE (URL, WS, Alert phone, scan APK): [mobile-fe-handoff.md](./mobile-fe-handoff.md).

## Services

| Service | Port | Docs | Role |
|---------|------|------|------|
| **Social** (`backend-app`) | `:8080` | [social/README.md](./social/README.md) · [social/feed.md](./social/feed.md) | Auth JWT, seller, partnership, media, matching, **pet feed**, chat WebSocket |
| **Commerce** (`pawmble-commerce`) | `:8081` | [commerce/README.md](./commerce/README.md) | Nearby places, market, cart, checkout, orders |
| **Gateway** (`pawmble-gateway`) | `:8082` | [gateway/README.md](./gateway/README.md) | QRIS Midtrans/DOKU (internal + PG callbacks) |
| **Community** (`pawmble-community`) | `:8083` | [community/README.md](./community/README.md) · [community/member-pets.md](./community/member-pets.md) · [community/join-requests.md](./community/join-requests.md) · [community/notifications-sse.md](./community/notifications-sse.md) · [community/notifications-fcm.md](./community/notifications-fcm.md) | Communities, members, feed, events, discussion, **PawTalk group chat**, join/invite pilih pet, join request private, SSE + FCM notifikasi |
| **Kind** (`pawmble-kind`) | `:8084` | [kind/README.md](./kind/README.md) | Paw Kind: stray reports, nearby feed, help, comments, contributions |
| **Alert** (`pawmble-alert`) | `:8085` | [alert/README.md](./alert/README.md) | Paw Alert: lost/found, nearby, sighting, reunited, contact, chat, meetup, share |

## Architecture

```
Mobile ──Bearer JWT──► Social (:8080)          auth / seller / upload / chat REST
Mobile ──WS+token────► Social (:8080)/ws/chat  realtime 1-1 match chat
Mobile ──Bearer JWT──► Commerce (:8081)        nearby, market, cart, checkout
Mobile ──Bearer JWT──► Community (:8083)       communities, posts, events, groups
Mobile ──Bearer JWT──► Kind (:8084)            stray reports / Paw Kind
Mobile ──Bearer JWT──► Alert (:8085)           lost/found Paw Alert
Kind ──internal──────► Social                  introspect + FCM push
Kind ──read-only─────► Social MySQL            users preview
Alert ──internal──────► Social                 introspect + FCM push
Alert ──read-only─────► Social MySQL           users + phone preview
Mobile ──WS+token────► Community (:8083)/ws/pawtalk  group chat realtime
Mobile ──SSE─────────► Community (:8083)/sse/notifications  notifikasi foreground
Mobile ◄──FCM──────── Social (:8080)           push background (token di `/devices`)
Commerce ──internal──► Gateway (:8082)         create QRIS
Community ──internal─► Social                  introspect (+ is_partnership) + FCM push
PG webhook ──────────► Gateway                 midtrans/doku callback
Gateway ──internal──► Commerce                 mark-paid (amount match)
```

Mobile **tidak** memanggil gateway secara langsung. Flow bayar lewat response `POST /orders/checkout` di commerce.

## Response envelope (semua REST)

Semua HTTP JSON (social, commerce, community, gateway) memakai kontrak yang sama. HTTP status code tetap di header; `code` adalah string-nya.

```json
{
  "code": "200",
  "status": "SUCCESS",
  "message": "Success",
  "data": {}
}
```

| Field | Isi |
|-------|-----|
| `code` | `"200"` · `"201"` · `"400"` · `"401"` · `"403"` · `"404"` · `"500"` · … |
| `status` | `SUCCESS` (2xx) atau `ERROR` (4xx/5xx) |
| `message` | teks manusia; error memakai pesan yang sama seperti sebelumnya |
| `data` | payload. Kalau tidak ada isi → `{}` |

Contoh sukses list: `data` berisi object lama minus `status` HTTP, misalnya `{ "posts": [ ... ] }`.  
Contoh error: `{ "code": "401", "status": "ERROR", "message": "invalid or expired access token", "data": {} }`.

## Auth (semua service mobile)

```http
Authorization: Bearer <access_token>
```

Token sama dari social login. Commerce & community validasi lewat introspect internal ke social.

Error umum: `401 invalid or expired access token`.

## Suggested mobile flows

### Nearby

1. Login → JWT  
2. `GET /places/nearby?lat&lng` (commerce)  
3. Detail / favorite / review  
4. Submit place → tunggu approve  

### Become seller + sell

1. `POST /sellers` (social) → tunggu `approved`  
2. `POST /products` + variants (commerce)  
3. Update stock / kelola `GET /orders/seller`  

### Buy with QRIS

1. Browse products → cart (satu seller)  
2. `POST /orders/checkout` + `idempotency_key`  
3. Tampilkan QR dari `payment.qr_image_url`  
4. Poll `GET /orders/:id` sampai `paid` / `cancelled`  

### Paw Kind

1. Upload foto social `POST /uploads`  
2. `POST /strays` (lat/lng + photos)  
3. Home/map `GET /strays/nearby?lat&lng`  
4. Help `POST /strays/:id/help` · update status `POST /strays/:id/updates`  
Detail: [kind/README.md](./kind/README.md).

### Paw Alert

1. Upload foto social `POST /uploads`  
2. Lost `POST /alerts` `{ "kind": "lost", ... }` · Found `kind: found`  
3. Home/map `GET /alerts/nearby?lat&lng`  
4. Sighting `POST /alerts/:id/sightings` · contact `GET /alerts/:id/contact` · reunited `POST /alerts/:id/reunited`  
5. Chat `POST /alerts/:id/chats` + messages · meetup `POST .../meetups` · share `GET /alerts/:id/share`  
6. UI Figma (modal meetup, share sheet, bubble chat, empty map) diatur FE — kontrak API sudah lengkap; lihat [alert/README.md](./alert/README.md) bagian **UI di FE**.  
Detail: [alert/README.md](./alert/README.md).

### Communities

1. `GET /communities/home` / discover / join (pilih pet dulu, bisa multiple — [community/member-pets.md](./community/member-pets.md); private → pending, lihat [community/join-requests.md](./community/join-requests.md))  
2. Partnership → `POST /communities`  
3. Composer `POST /posts` + `community_id`  
4. Events `GET /communities/events` + RSVP  
5. Open Discussion `GET /posts/:id/discussion`  
6. Feed + post (upload media dulu ke social `/uploads` jika perlu)  
7. Invite → `POST /communities/:id/invites`; accept wajib `{ "pet_ids" }` — [community/member-pets.md](./community/member-pets.md)  
8. PawTalk group → `POST /communities/:id/pawtalk/groups` + WS `/api/v1/ws/pawtalk`  

### Social pet feed

1. Timeline `GET /pets/:id/feed`  
2. Post foto/video multipart `POST /pets/:id/feed`  
3. Comment (teks/gambar/video) `POST /pets/:id/feed/:postId/comments`  
4. Recommend ke match `POST /pets/:id/feed/:postId/recommend`  
Detail: [social/feed.md](./social/feed.md).

### Chat (local-first)

1. Simpan pesan di **local storage**  
2. Live 1-1: WebSocket social `/api/v1/ws/chat`  
3. Live group (PawTalk komunitas): WebSocket community `/api/v1/ws/pawtalk`  
4. Reinstall / clear cache: `GET /matches/:id/messages?after_id=` atau `GET /pawtalk/groups/:id/messages?after_id=`  

## Error patterns

| HTTP | Typical meaning |
|------|-----------------|
| 400 | validation, total mismatch, multi-seller cart |
| 401 | token invalid/expired → re-login |
| 403 | bukan owner / bukan admin / set paid dilarang / seller belum approved / partnership required |
| 404 | resource not found |
| 409 | conflict (stock, seller already applied, status race) |
| 503 | cart/redis/checkout sementara down |

## Health checks

| Service | Liveness | Readiness |
|---------|----------|-----------|
| Social | `GET :8080/healthz` | `GET :8080/healthz/readiness` |
| Commerce | `GET :8081/healthz` | `GET :8081/healthz/readiness` |
| Gateway | `GET :8082/healthz` | `GET :8082/healthz/readiness` |
| Community | `GET :8083/healthz` | `GET :8083/healthz/readiness` |
| Kind | `GET :8084/healthz` | `GET :8084/healthz/readiness` |
| Alert | `GET :8085/healthz` | `GET :8085/healthz/readiness` |

## Ops env (bukan mobile)

Samakan token antar service — lihat masing-masing service README + `.env.example`.

| Variable | Social | Commerce | Gateway | Community | Kind | Alert |
|----------|--------|----------|---------|-----------|------|-------|
| `INTERNAL_SERVICE_TOKEN` | introspect / seller / partnership / FCM internal push | call social | — | call social | call social | call social |
| `FIREBASE_CREDENTIALS_FILE` | service account JSON untuk kirim FCM | — | — | — |
| `GATEWAY_SERVICE_TOKEN` / `COMMERCE_SERVICE_TOKEN` | — | call gateway + receive mark-paid | mark-paid ke commerce | — |

## Changelog scope

- Seller apply/status + partnership flag (social)  
- Media upload Cloudflare R2 + chat WebSocket + delta sync  
- Paw Nearby / Market / cart / checkout 1-seller / hold 30 menit  
- QRIS Midtrans & DOKU + mark-paid amount-safe  
- Paw Communities MVP + PawTalk group chat (REST + WebSocket)  
- Paw Kind stray reports (`pawmble-kind` `:8084`, DB `pawmble_kind`) ([kind/README.md](./kind/README.md))
- Paw Alert lost/found (`pawmble-alert` `:8085`, DB `pawmble_alert`) ([alert/README.md](./alert/README.md))
- Places WhatsApp / phone / maps_url (commerce)
- Ads extra-swipe + Gold entitlement (social `swipe_quota`)
- Community join/invite pilih pet (multiple) + detail member profile + pets ([community/member-pets.md](./community/member-pets.md))  
- Community private join request + staff approve/reject + inbox notifikasi ([community/join-requests.md](./community/join-requests.md))  
- Community notification SSE foreground ([community/notifications-sse.md](./community/notifications-sse.md))  
- Community notification FCM background ([community/notifications-fcm.md](./community/notifications-fcm.md))  
- Social pet feed: video post, comment + gambar/video/reply, recommend ke match  ([social/feed.md](./social/feed.md))  
