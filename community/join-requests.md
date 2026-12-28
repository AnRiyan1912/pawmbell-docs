# Community join request + approval + notifikasi

Update untuk **private community**: user request join, owner/admin/moderator approve atau reject, dan inbox notifikasi.

Kontrak umum community: [README.md](./README.md).  
Join/invite wajib pilih pet (bisa multiple) + detail member: [member-pets.md](./member-pets.md).

| | |
|--|--|
| Base URL | `http://HOST:8083` · prod `https://api-community.pawmble.id` |
| Prefix | `/api/v1` |
| Auth | `Authorization: Bearer <access_token>` |
| Envelope | `{ "code", "status", "message", "data" }` |

Notifikasi disimpan di DB community (`community_notifications`). Inbox REST tetap sumber kebenaran. Saat app foreground, sambungkan SSE: [notifications-sse.md](./notifications-sse.md). Saat app background / tertutup: FCM [notifications-fcm.md](./notifications-fcm.md). Badge: `unread_notification_count` di home, atau `unread_count` di inbox.

---

## Rules

| Aksi | Hasil |
|------|--------|
| Join **public** | Langsung `membership.status = active`. Tidak ada request, tidak ada notifikasi. |
| Join **private** | `membership.status = pending`. Staff dapat `join_request`. |
| Join ulang saat masih `pending` | Idempotent: membership pending yang sama, **tidak** dobel notifikasi. |
| Approve | Status jadi `active`, `member_count + 1`, pemohon dapat `join_approved`. |
| Reject | Baris pending dihapus. Pemohon dapat `join_rejected` dan boleh request lagi. |
| Leave saat `pending` | Request dibatalkan. |
| Siapa approve / reject / lihat request | Member **active** dengan role `owner` · `admin` · `moderator` |
| `pending_count` | Hanya diisi untuk staff. Member biasa / non-member = `0`. |
| `GET .../members` | Default `status=active`. `status=pending` hanya staff. |

Invite (staff mengundang user) tetap alur terpisah: [README.md](./README.md) bagian invites. Accept invite langsung `active`, tidak lewat join request.

---

## Flow mobile

### Pemohon (user biasa)

1. Discover / detail community private → picker pet (multi) → `POST /communities/:id/join` `{ "pet_ids" }` — [member-pets.md](./member-pets.md)
2. Response `membership.status = pending` → tampilkan “Menunggu persetujuan”
3. Home: `pending_joins` berisi community yang masih pending
4. Inbox: `GET /communities/notifications` — tunggu `join_approved` atau `join_rejected`
5. Approved → buka community, sekarang `membership_status = active`
6. Rejected / batal → `POST /communities/:id/leave` (pending) atau request lagi setelah reject

### Owner / admin / moderator

1. Home: `pending_join_requests` + `unread_notification_count`
2. Atau `GET /communities/join-requests` (semua community yang dikelola)
3. Per community: `GET /communities/:id/join-requests`
4. Approve: `POST /communities/:id/members/:userId/approve`
5. Reject: `POST /communities/:id/members/:userId/reject`
6. Tandai inbox: `POST /communities/notifications/read`

---

## Endpoints

| Method | Path | Siapa | Notes |
|--------|------|--------|--------|
| POST | `/communities/:id/join` | User login | Body `{ "pet_ids": [1,2] }` wajib. Public `active` / private `pending` |
| POST | `/communities/:id/leave` | Member / pemohon pending | Owner tidak boleh leave |
| GET | `/communities/:id` | User login | `membership_status`; `pending_count` hanya staff |
| GET | `/communities/home` | User login | `pending_joins`, `pending_join_requests`, `unread_notification_count` |
| GET | `/communities/join-requests` | Staff | Semua request pending di community yang dikelola |
| GET | `/communities/:id/join-requests` | Staff community itu | Request pending satu community |
| GET | `/communities/:id/members?status=pending` | Staff | Alternatif list pending |
| POST | `/communities/:id/members/:userId/approve` | Staff | `{ "membership" }` |
| POST | `/communities/:id/members/:userId/reject` | Staff | `data: {}` |
| GET | `/communities/notifications` | User login | Inbox. Query `limit` (default 20, max 50), `before_id` |
| POST | `/communities/notifications/read` | User login | `{ "ids": [1,2] }`; body kosong / `ids` kosong = semua unread |

---

## Join private

`POST /api/v1/communities/:id/join`

```json
{ "pet_ids": [44, 45] }
```

**200** private:

```json
{
  "code": "200",
  "status": "SUCCESS",
  "message": "Success",
  "data": {
    "membership": {
      "id": 41,
      "community_id": 2,
      "user_id": 23,
      "role": "member",
      "status": "pending",
      "joined_at": "2026-12-25T07:10:00Z"
    }
  }
}
```

Public: `status` = `active`.

Detail setelah request:

`GET /api/v1/communities/:id`

```json
{
  "community": { "id": 2, "name": "Private Cat Club", "privacy": "private" },
  "membership_role": "member",
  "membership_status": "pending",
  "pending_count": 0
}
```

Pemohon melihat `membership_status: "pending"`. Tombol Join diganti status menunggu. `pending_count` untuk pemohon tetap `0`.

Batal request: `POST /api/v1/communities/:id/leave` → `200 data: {}`.

---

## Home (field baru)

`GET /api/v1/communities/home`

Selain field lama (`my_communities`, `feed_preview`, `upcoming_events`, `pending_invites`):

```json
{
  "pending_joins": [
    {
      "id": 2,
      "name": "Private Cat Club",
      "slug": "private-cat-club",
      "privacy": "private",
      "membership_role": "member",
      "membership_status": "pending"
    }
  ],
  "pending_join_requests": [
    {
      "id": 41,
      "community_id": 2,
      "user_id": 23,
      "role": "member",
      "status": "pending",
      "joined_at": "2026-12-25T07:10:00Z",
      "user": {
        "user_id": 23,
        "full_name": "Bimo",
        "profile_picture_url": "https://cdn.pawmble.id/uploads/u.jpg"
      },
      "community": {
        "id": 2,
        "name": "Private Cat Club",
        "slug": "private-cat-club",
        "privacy": "private"
      },
      "pets": [
        { "id": 44, "name": "Max", "species": "Golden Retriever", "photo": "https://..." }
      ]
    }
  ],
  "unread_notification_count": 1
}
```

| Field | Untuk | Isi |
|-------|--------|-----|
| `pending_joins` | Pemohon | Community yang join-nya masih `pending`. Tidak masuk `my_communities` (itu hanya `active`). |
| `pending_join_requests` | Staff | Semua pemohon pending di community yang kamu owner/admin/mod. User biasa = `[]`. |
| `unread_notification_count` | Semua | Badge inbox community |

Array kosong selalu `[]`, bukan `null`.

---

## List join requests

### Semua community yang dikelola

`GET /api/v1/communities/join-requests`

```json
{
  "code": "200",
  "status": "SUCCESS",
  "message": "Success",
  "data": {
    "requests": [
      {
        "id": 41,
        "community_id": 2,
        "user_id": 23,
        "role": "member",
        "status": "pending",
        "joined_at": "2026-12-25T07:10:00Z",
        "user": { "user_id": 23, "full_name": "Bimo", "profile_picture_url": "https://..." },
        "community": { "id": 2, "name": "Private Cat Club", "slug": "private-cat-club" },
        "pets": [
          { "id": 44, "name": "Max", "species": "Golden Retriever", "photo": "https://..." }
        ]
      }
    ]
  }
}
```

### Satu community

`GET /api/v1/communities/:id/join-requests`

Bentuk `data.requests` sama (termasuk `pets[]` yang dipilih pemohon). Bukan staff → `403 insufficient permissions`.

Staff juga bisa: `GET /api/v1/communities/:id/members?status=pending` → `data.members` (tanpa object `community`). Default members tanpa query = hanya `active`.

---

## Approve

`POST /api/v1/communities/:id/members/:userId/approve`

**200**

```json
{
  "code": "200",
  "status": "SUCCESS",
  "message": "Success",
  "data": {
    "membership": {
      "id": 41,
      "community_id": 2,
      "user_id": 23,
      "role": "member",
      "status": "active",
      "joined_at": "2026-12-25T07:10:00Z"
    }
  }
}
```

Jika target sudah `active`, endpoint tetap `200` dan mengembalikan membership itu (tidak error).  
Bukan staff → `403 insufficient permissions`.

---

## Reject

`POST /api/v1/communities/:id/members/:userId/reject`

**200** `data: {}`

Setelah reject, user **bukan** member lagi dan bisa `POST .../join` ulang.  
Target tidak pending → `400 join request is not pending` atau `400 join request not found`.  
Bukan staff → `403 insufficient permissions`.

---

## Notifikasi

Tipe:

| `type` | Penerima | Kapan | `actor` |
|--------|----------|--------|---------|
| `join_request` | Owner / admin / moderator community | User baru request join private | Pemohon |
| `join_approved` | Pemohon | Staff approve | Staff yang approve |
| `join_rejected` | Pemohon | Staff reject | Staff yang reject |
| `community_invite` | Invitee | Owner/staff invite (saat create `invite_user_ids` atau `POST .../invites`) | Inviter |
| `added_as_admin` | User di `admin_user_ids` | Create community; langsung jadi member `admin` `active` | Creator |
| `added_as_moderator` | User di `moderator_user_ids` | Create community; langsung jadi member `moderator` `active` | Creator |

Foreground: SSE [notifications-sse.md](./notifications-sse.md). Background / app tertutup: FCM [notifications-fcm.md](./notifications-fcm.md). Inbox REST tetap dipakai saat buka app / reconnect.

### List

`GET /api/v1/communities/notifications?limit=20&before_id=`

Newest first. `before_id` = `id` terakhir di page sebelumnya.

```json
{
  "code": "200",
  "status": "SUCCESS",
  "message": "Success",
  "data": {
    "unread_count": 1,
    "notifications": [
      {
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
    ]
  }
}
```

Tap notifikasi:

- `join_request` → layar join requests community (`community_id`)
- `join_approved` → detail community
- `join_rejected` → detail community (bisa request lagi)
- `community_invite` → pending invite / accept (`GET /communities/invites`)
- `added_as_admin` / `added_as_moderator` → detail community (sudah `active`)

### Mark read

`POST /api/v1/communities/notifications/read`

Semua unread:

```json
{}
```

Sebagian:

```json
{ "ids": [9, 10] }
```

**200** `data: {}`. Idempotent.

---

## Errors

| HTTP | Typical `message` |
|------|-------------------|
| 400 | `join request not found`, `join request is not pending`, `owner cannot leave`, `invalid community id`, `invalid user id` |
| 401 | `invalid or expired access token` |
| 403 | `insufficient permissions` |
| 404 | `community not found` |

Join community yang tidak ada saat ini dibungkus `400` dari handler join (pesan error load community).

---

## Contoh urutan

Private community `id=2`, owner `19`, pemohon `23`.

```http
POST /api/v1/communities/2/join
Authorization: Bearer <token_23>
```

→ `membership.status = pending`  
→ owner `19` dapat notifikasi `join_request`

```http
GET /api/v1/communities/2/join-requests
Authorization: Bearer <token_19>
```

```http
POST /api/v1/communities/2/members/23/approve
Authorization: Bearer <token_19>
```

→ `membership.status = active`  
→ user `23` dapat notifikasi `join_approved`

Tolak:

```http
POST /api/v1/communities/2/members/23/reject
Authorization: Bearer <token_19>
```
