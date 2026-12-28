# Community notification SSE

Realtime notifikasi community saat app **foreground**. Inbox REST tetap sumber kebenaran. Background / app tertutup: FCM [notifications-fcm.md](./notifications-fcm.md).

Kontrak join request + inbox: [join-requests.md](./join-requests.md).  
Kontrak umum: [README.md](./README.md).

| | |
|--|--|
| Base URL | `http://HOST:8083` · prod `https://api-community.pawmble.id` |
| Stream | `GET /api/v1/sse/notifications` |
| Content-Type response | `text/event-stream` |

Tidak ada perubahan skema DB. Event SSE hanya fan-out dari row `community_notifications` yang sudah ada.

---

## Kapan dipakai

| Kondisi app | Yang dipakai |
|-------------|--------------|
| Foreground | SSE ini → toast + update badge |
| Background / tertutup | FCM [notifications-fcm.md](./notifications-fcm.md) |
| Buka app / reconnect | `GET /communities/notifications` atau `GET /communities/home` |

FE **tidak** menembak FCM. SSE hanya satu arah: backend → Flutter.

Jangan polling REST berulang selama SSE tersambung. Setelah event masuk, FE boleh refresh inbox jika perlu detail lengkap.

---

## Connect

```
GET /api/v1/sse/notifications
Authorization: Bearer <access_jwt>
Accept: text/event-stream
```

Alternatif untuk klien yang tidak bisa set header:

```
GET /api/v1/sse/notifications?access_token=<access_jwt>
```

Token invalid → `401 invalid or expired access token`.

Satu user boleh beberapa koneksi (HP + reconnect). Event dikirim ke semua koneksi user itu.

Hub in-memory, satu replica. Restart service = klien reconnect, lalu sync REST.

---

## Format SSE

Setiap event:

```
event: <name>
data: <json>
```

Heartbeat server tiap ~20 detik (komentar SSE, abaikan):

```
: ping
```

### `hello` — langsung setelah connect

```
event: hello
data: {"type":"hello","user_id":19,"unread_count":1}
```

Pakai `unread_count` untuk badge awal.

### `notification` — ada notifikasi baru

```
event: notification
data: {
  "type": "notification",
  "user_id": 19,
  "unread_count": 2,
  "notification": {
    "id": 9,
    "user_id": 19,
    "actor_user_id": 23,
    "community_id": 2,
    "type": "join_request",
    "read_at": null,
    "created_at": "2026-12-25T07:10:00Z",
    "actor": { "user_id": 23, "full_name": "Bimo", "profile_picture_url": "https://..." },
    "community": { "id": 2, "name": "Private Cat Club", "slug": "private-cat-club", "privacy": "private" }
  }
}
```

`notification.type`:

| `type` | Penerima | Tap |
|--------|----------|-----|
| `join_request` | Owner / admin / moderator | layar join requests `community_id` |
| `join_approved` | Pemohon | detail community |
| `join_rejected` | Pemohon | detail community |
| `community_invite` | Invitee | pending invites / accept |
| `added_as_admin` | Admin yang ditunjuk saat create | detail community |
| `added_as_moderator` | Moderator yang ditunjuk saat create | detail community |

Update badge dari `unread_count`. Tampilkan toast dari `notification`.

### `unread` — setelah mark read

Dipublish setelah `POST /communities/notifications/read`.

```
event: unread
data: {"type":"unread","user_id":19,"unread_count":0}
```

Berguna jika user mark read di device lain.

---

## Flow Flutter

1. Login → JWT
2. App foreground → buka SSE `/api/v1/sse/notifications`
3. `hello` → set badge
4. `notification` → toast + badge + optional refresh inbox
5. User buka inbox → `GET /communities/notifications`
6. Mark read → `POST /communities/notifications/read`
7. App pause / logout → tutup SSE
8. Resume → sambung lagi; kalau event terlewat, sync REST (`before_id` / home)

Jangan andalkan SSE untuk history. SSE tidak menyimpan event. Reconnect = `hello` + REST.

---

## REST yang tetap dipakai

| Method | Path | Notes |
|--------|------|--------|
| GET | `/api/v1/communities/notifications` | Inbox |
| POST | `/api/v1/communities/notifications/read` | Mark read; memicu SSE `unread` |
| GET | `/api/v1/communities/home` | `unread_notification_count` |

---

## Nginx / proxy

SSE butuh proxy yang tidak buffer response:

```nginx
location /api/v1/sse/ {
    proxy_pass http://127.0.0.1:8083;
    proxy_http_version 1.1;
    proxy_set_header Connection "";
    proxy_set_header Host $host;
    proxy_buffering off;
    proxy_cache off;
    proxy_read_timeout 3600s;
}
```

Tanpa `proxy_buffering off`, event bisa tertahan atau koneksi putus.

WebSocket PawTalk (`/api/v1/ws/pawtalk`) tetap terpisah. Jangan campur notifikasi ke socket chat.

---

## Errors

| HTTP | Typical `message` |
|------|-------------------|
| 401 | `invalid or expired access token` |
| 503 | `notification stream unavailable` |
