# Community notification FCM (background)

Push notifikasi community saat app **background** atau **ditutup**. Tray OS yang menampilkan notifikasi. Inbox REST tetap sumber kebenaran.

Foreground tetap SSE: [notifications-sse.md](./notifications-sse.md).  
Join request + inbox: [join-requests.md](./join-requests.md).

Tidak ada perubahan skema DB community. Token FCM tetap di social (`device_tokens`). Flutter **tidak** menembak FCM.

| | |
|--|--|
| Register token | Social `POST /api/v1/devices` (sudah dipakai match/like/chat) |
| Pengirim | Community → social `POST /api/v1/internal/push` → FCM |
| Kapan dikirim | Setelah row `community_notifications` dibuat |

Jika Firebase credential social kosong, API tetap jalan. Push di-skip.

---

## Kapan dipakai

| Kondisi app | Yang dipakai |
|-------------|--------------|
| Foreground | SSE → toast + badge. FCM juga bisa sampai; OS biasanya tidak menaruh tray. |
| Background / tertutup | FCM tray |
| Buka app / reconnect | `GET /communities/notifications` atau `GET /communities/home` |
| Tap tray | App terbuka. Deep-link Flutter menyusul. |

Satu event join menghasilkan **satu** row inbox, **satu** SSE (jika koneksi hidup), dan **satu** FCM ke semua device user itu.

---

## Flow

1. Flutter login → daftar FCM token ke social `POST /api/v1/devices`
2. User A request join private → community simpan notifikasi staff
3. Community kirim SSE ke staff yang sedang online di app
4. Community minta social kirim FCM ke device staff
5. HP staff yang terkunci menampilkan tray
6. Staff tap tray → app terbuka. Deep-link Flutter menyusul di sisi mobile.
7. Approve / reject → pemohon dapat FCM `join_approved` / `join_rejected`

Gagal FCM **tidak** menggagalkan join/approve/reject. Inbox REST tetap ada.

---

## Payload FCM

Social mengirim `notification` + `data`. Semua nilai `data` string.

### `join_request` — ke owner / admin / moderator

- Title: `Join request`
- Body: `<actor> requested to join <community>`

```json
{
  "type": "join_request",
  "community_id": "2",
  "notification_id": "9",
  "actor_user_id": "23",
  "actor_name": "Bimo",
  "community_name": "Private Cat Club"
}
```

### `join_approved` — ke pemohon

- Title: `Join approved`
- Body: `You were approved to join <community>`

```json
{
  "type": "join_approved",
  "community_id": "2",
  "notification_id": "10",
  "actor_user_id": "19",
  "actor_name": "Owner",
  "community_name": "Private Cat Club"
}
```

### `join_rejected` — ke pemohon

- Title: `Join rejected`
- Body: `Your request to join <community> was rejected`

```json
{
  "type": "join_rejected",
  "community_id": "2",
  "notification_id": "11",
  "actor_user_id": "19",
  "actor_name": "Owner",
  "community_name": "Private Cat Club"
}
```

### `community_invite` — ke invitee (create `invite_user_ids` atau `POST .../invites`)

- Title: `Community invite`
- Body: `<actor> invited you to join <community>`

```json
{
  "type": "community_invite",
  "community_id": "2",
  "notification_id": "12",
  "actor_user_id": "7",
  "actor_name": "Owner",
  "community_name": "Golden Retriever Lovers"
}
```

Tap → `GET /communities/invites` lalu accept (wajib `pet_ids`) / decline.

### `added_as_admin` / `added_as_moderator` — ke user di create body

Admin/moderator saat create **langsung** `active` (bukan pending invite).

- Title: `Added as admin` / `Added as moderator`
- Body: `<actor> added you as admin of <community>`

```json
{
  "type": "added_as_admin",
  "community_id": "2",
  "notification_id": "13",
  "actor_user_id": "7",
  "actor_name": "Owner",
  "community_name": "Golden Retriever Lovers",
  "role": "admin"
}
```

Moderator: `"type": "added_as_moderator"`, `"role": "moderator"`.

Payload membawa `community_id` supaya mobile nanti bisa membuka detail community.

---

## Internal social (bukan mobile)

Community memanggil ini. Mobile **jangan** panggil.

```http
POST /api/v1/internal/push
X-Internal-Token: <INTERNAL_SERVICE_TOKEN>
Content-Type: application/json
```

```json
{
  "user_id": 19,
  "title": "Join request",
  "body": "Bimo requested to join Private Cat Club",
  "data": {
    "type": "join_request",
    "community_id": "2",
    "notification_id": "9",
    "actor_user_id": "23",
    "actor_name": "Bimo",
    "community_name": "Private Cat Club"
  }
}
```

**200** `{ "status": 200 }` — dikirim async. Token invalid dihapus oleh social seperti push match/like/chat.

| HTTP | Arti |
|------|------|
| 400 | `user_id` / `title` / `body` / `data.type` kosong |
| 401 | `X-Internal-Token` salah |

`INTERNAL_SERVICE_TOKEN` community harus sama dengan social. Social butuh `FIREBASE_CREDENTIALS_FILE`.

---

## Mobile (kontrak payload)

Pekerjaan Flutter tidak termasuk di update backend ini. Token device tetap didaftarkan seperti sekarang lewat social `POST /api/v1/devices`.

OS menampilkan tray dari field `notification` (`title` + `body`) saat app background/tertutup. Field `data` di atas siap dipakai mobile nanti untuk deep-link.

Izin notifikasi OS harus granted. Tanpa token di `device_tokens`, FCM di-skip; inbox tetap terisi.

---

## REST / SSE yang tetap dipakai

| Method | Path | Notes |
|--------|------|--------|
| GET | `/api/v1/communities/notifications` | Inbox |
| POST | `/api/v1/communities/notifications/read` | Mark read |
| GET | `/api/v1/sse/notifications` | Foreground [notifications-sse.md](./notifications-sse.md) |
| POST | `/api/v1/devices` | Social; daftar token FCM |
