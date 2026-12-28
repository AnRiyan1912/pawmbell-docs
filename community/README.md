# Community (`pawmble-community`) — `:8083`

Communities, members, invites, feed posts, events, discussion, **PawTalk group chat** (REST + WebSocket).

| | |
|--|--|
| Base URL | `http://HOST:8083` · prod `https://api-community.pawmble.id` |
| Prefix | `/api/v1` (kecuali health) |
| Auth | `Authorization: Bearer <access_token>` (introspect ke social) |
| Envelope | `{ "code": "200", "status": "SUCCESS", "message": "Success", "data": {} }` |

Run lokal / Docker: [`pawmble-community/README.md`](../../pawmble-community/README.md).

Profil user (`full_name`, `profile_picture_url`, `latitude`, `longitude`) dibaca **read-only** dari schema social `pawmble_db.users` (env `SOCIAL_DB_NAME`). JWT tetap lewat HTTP introspect. Community **tidak** menulis tabel users.

Object `user` / `author` / `owner` / `creator` / `sender` / `inviter` / `invitee`:

```json
{
  "user_id": 23,
  "full_name": "Truecuks",
  "profile_picture_url": "https://cdn.pawmble.id/uploads/u.jpg",
  "latitude": -6.2,
  "longitude": 106.8
}
```

Muncul di members (`user`), community detail (`owner`), feed/posts/comments/discussion (`author`), events (`creator` / RSVP `user`), invites (`inviter` / `invitee`), PawTalk (`owner` / `sender` / member `user`). User yang tidak ada di social DB → field di-omit.

Setiap request yang lolos auth menandai user **online** (±5 menit). Tidak ada endpoint presence terpisah.

PawTalk group chat: REST history + WebSocket `/api/v1/ws/pawtalk` (bukan 1-1 match di social).

Join / invite pilih pet (bisa multiple) + detail member: [member-pets.md](./member-pets.md).  
Join private + approval staff + inbox notifikasi: [join-requests.md](./join-requests.md).  
Realtime notifikasi foreground (SSE): [notifications-sse.md](./notifications-sse.md).  
Push background / app tertutup (FCM): [notifications-fcm.md](./notifications-fcm.md).

Media: upload dulu ke social `POST /api/v1/uploads`, lalu kirim URL (`cover_url`, `avatar_url`, `media[].url`).

---

## Rules

| Aksi | Siapa |
|------|--------|
| `POST /communities` | **Partnership only** (`is_partnership=true` di social) |
| Join public | Langsung `active`; `{ "pet_ids" }` wajib — [member-pets.md](./member-pets.md) |
| Join private | `pending` sampai approve owner/admin/mod; `{ "pet_ids" }` wajib — [join-requests.md](./join-requests.md) · [member-pets.md](./member-pets.md) |
| Post, comment, discussion, RSVP | Member `active` |
| Pin post, create/update/delete event, invite, remove member, approve/reject join | Owner / admin / moderator |
| Edit / hapus post | Author atau owner / admin / moderator |
| `PATCH /communities/:id`, `PATCH` role member | Owner / admin |
| `DELETE /communities/:id` | Owner |
| Leave | Bukan owner; otomatis keluar semua grup PawTalk di community itu |
| New Group / kirim pesan PawTalk | Member komunitas `active` |
| Edit Group, add/kick member grup | Owner **grup** |
| Exit Group | Semua member grup |

Role komunitas: `owner` · `admin` · `moderator` · `member`  
Status member: `active` · `pending`  
`pet_type`: `dogs` · `cats` · `rabbits` · `birds` · `other`  
`privacy`: `public` · `private`  
Role grup PawTalk: `owner` (creator / hasil transfer exit) · `member`. Edit / add / kick = **owner** grup.

---

## Endpoint index

| Area | Path |
|------|------|
| Home | `GET /communities/home` · `/mine` · `/discover` · `/search` |
| Community | `POST/GET/PATCH/DELETE /communities` · `/join` · `/leave` |
| Members | `GET .../members` · `GET .../members/:userId` · `PATCH` role · `DELETE` kick · `POST .../approve` · `POST .../reject` · [member-pets.md](./member-pets.md) |
| Join requests | `GET /communities/join-requests` · `GET .../:id/join-requests` · [join-requests.md](./join-requests.md) |
| Notifications | `GET /communities/notifications` · `POST /communities/notifications/read` · `SSE /sse/notifications` · FCM background · [notifications-sse.md](./notifications-sse.md) · [notifications-fcm.md](./notifications-fcm.md) |
| Invites | `GET /communities/invite-candidates` · `POST/GET .../invites` · `GET /communities/invites` · accept/decline |
| Posts | `POST /posts` · `GET/PATCH/DELETE /posts/:id` · like/bookmark/comments/discussion/pin |
| Events | `GET /communities/events` · `.../:id/events` · `GET/PATCH/DELETE /events/:id` · rsvp · rsvps |
| PawTalk | `.../pawtalk/groups` · `/pawtalk/groups/:id` · messages · attachments · `WS /ws/pawtalk` |
| Health | `GET /healthz` · `GET /healthz/readiness` |

---

## 1. Home / discover / search

### Home

`GET /api/v1/communities/home`

```json
{
  "code": "200",
  "status": "SUCCESS",
  "message": "Success",
  "data": {
    "my_communities": [
      {
        "id": 1,
        "name": "Golden Retriever Club",
        "slug": "golden-retriever-club",
        "avatar_url": "https://cdn.pawmble.id/uploads/a.jpg",
        "cover_url": "https://cdn.pawmble.id/uploads/b.jpg",
        "pet_type": "dogs",
        "privacy": "public",
        "member_count": 42,
        "membership_role": "member",
        "membership_status": "active",
        "pending_count": 0,
        "new_posts_count": 3,
        "last_activity_at": "2026-12-19T04:12:00Z",
        "online_count": 5,
        "online": true
      }
    ],
    "feed_preview": [
      {
        "id": 88,
        "community_id": 1,
        "community_name": "Golden Retriever Club",
        "community_slug": "golden-retriever-club",
        "community_avatar_url": "https://...",
        "author_user_id": 7,
        "author": {
          "user_id": 7,
          "full_name": "Ayu",
          "profile_picture_url": "https://cdn.pawmble.id/uploads/u.jpg",
          "latitude": -6.2,
          "longitude": 106.8
        },
        "body": "Morning park playdate with Milo!",
        "like_count": 128,
        "comment_count": 24,
        "media": [{ "url": "https://cdn.pawmble.id/uploads/x.jpg", "media_type": "photo" }],
        "created_at": "2026-12-19T03:50:00Z"
      }
    ],
    "upcoming_events": [
      {
        "id": 3,
        "community_id": 1,
        "community_name": "Golden Retriever Club",
        "title": "Weekend walk",
        "cover_url": "https://...",
        "location_name": "Taman Menteng",
        "starts_at": "2026-12-21T07:00:00Z",
        "ends_at": "2026-12-21T09:00:00Z",
        "going_count": 12,
        "my_rsvp": "going",
        "creator": { "user_id": 7, "full_name": "Ayu", "profile_picture_url": "https://...", "latitude": -6.2, "longitude": 106.8 }
      }
    ],
    "pending_joins": [],
    "pending_join_requests": [],
    "unread_notification_count": 0,
    "pending_invites": [
      {
        "id": 15,
        "community_id": 1,
        "inviter_user_id": 7,
        "invitee_user_id": 23,
        "status": "pending",
        "inviter": { "user_id": 7, "full_name": "Ayu", "profile_picture_url": "https://...", "latitude": -6.2, "longitude": 106.8 },
        "invitee": { "user_id": 23, "full_name": "Truecuks" },
        "community": { "id": 1, "name": "Golden Retriever Club", "slug": "golden-retriever-club" }
      }
    ]
  }
}
```

`new_posts_count` = post 24 jam terakhir. `online` = ada member last seen ≤ 5 menit.

### Mine

`GET /api/v1/communities/mine` → `data.communities` (CommunityCard sama home).

### Discover

`GET /api/v1/communities/discover?section=all&lat=-6.2&lng=106.8&radius_km=25&pet_type=dogs&category=training&privacy=public&q=&sort=members`

| Query | Required | Notes |
|-------|----------|-------|
| `section` | no | `all` (default) · `popular` · `recommended` · `nearby` · `new` |
| `lat`, `lng` | nearby | WGS84; tanpa ini `nearby` = `[]` |
| `radius_km` | no | default `25` |
| `pet_type` | no | |
| `category` | no | match `interest_tags` |
| `privacy` | no | `public` / `private` |
| `q` | no | name / description / slug |
| `sort` | no | `members` · `name` · default newest |

`section=all` mengisi `popular`, `recommended`, `nearby`, `new`, `trending`.  
Recommended memakai `pet_type` komunitas user jika user hanya punya satu jenis.

Tiap community di list punya penanda membership caller:

| Field | Artinya |
|-------|---------|
| `joined` | `true` jika sudah member **active** (tampilkan Joined / hide tombol Join) |
| `membership_status` | `active` · `pending` (private, menunggu approve) · kosong = belum gabung |
| `membership_role` | `owner` · `admin` · `moderator` · `member` jika sudah gabung |

```json
{
  "code": "200",
  "status": "SUCCESS",
  "message": "Success",
  "data": {
    "popular": [
      {
        "id": 1,
        "name": "Golden Retriever Club",
        "member_count": 24,
        "joined": true,
        "membership_status": "active",
        "membership_role": "member"
      },
      {
        "id": 2,
        "name": "Cat Cafe",
        "member_count": 8,
        "joined": false
      }
    ],
    "recommended": [],
    "nearby": [{ "community": { "id": 3, "joined": false }, "distance_km": 1.2 }],
    "new": [],
    "trending": ["cats", "goldenretriever"]
  }
}
```

Search `GET /communities/search` memakai field yang sama di `data.communities`.

### Search

`GET /api/v1/communities/search?q=Golden&pet_type=dogs&sort=members`

```json
{
  "code": "200",
  "status": "SUCCESS",
  "message": "Success",
  "data": {
    "communities": [],
    "trending": ["cats", "goldenretriever"]
  }
}
```

`trending` dari hashtag post (bisa terisi meski `q` kosong — untuk chip di layar search).

---

## 2. Community CRUD + members

| Method | Path | Notes |
|--------|------|--------|
| POST | `/api/v1/communities` | Partnership only; 201 `{ "community" }`; bukan partner → 403 `partnership required` |
| GET | `/api/v1/communities/:id` | `{ "data": { community, owner, membership_role, membership_status, pending_count, online_count, online } }` |
| PATCH | `/api/v1/communities/:id` | Owner/admin; field opsional |
| DELETE | `/api/v1/communities/:id` | Owner; soft delete |
| POST | `/api/v1/communities/:id/join` | `{ "pet_ids": [1,2] }` wajib ≥1 pet milik user; private → `pending` |
| POST | `/api/v1/communities/:id/leave` | 200 `data: {}`; owner → 400 `owner cannot leave`; pending = batal request; otomatis keluar semua grup PawTalk community itu |
| GET | `/api/v1/communities/:id/members?role=admin&q=12` | Default `status=active`. Staff boleh `status=pending`. Tiap member: `user` + `pets[]` (pet yang dipilih untuk community ini) |
| GET | `/api/v1/communities/:id/members/:userId` | Detail member: profile `user` + `pets` (1..n sesuai pilihan join/invite) |
| GET | `/api/v1/communities/:id/join-requests` | Staff; `{ "requests" }` — [join-requests.md](./join-requests.md) |
| GET | `/api/v1/communities/join-requests` | Staff; semua pending di community yang dikelola |
| DELETE | `/api/v1/communities/:id/members/:userId` | Staff; 200 `data: {}` |
| POST | `/api/v1/communities/:id/members/:userId/approve` | Staff; `{ "membership" }` |
| POST | `/api/v1/communities/:id/members/:userId/reject` | Staff; 200 `data: {}` |
| GET | `/api/v1/communities/notifications` | Inbox `{ "notifications", "unread_count" }` |
| POST | `/api/v1/communities/notifications/read` | `{ "ids": [1,2] }` atau `{}` = semua |
| GET | `/api/v1/sse/notifications` | SSE foreground. Detail: [notifications-sse.md](./notifications-sse.md) |
| FCM | Social `/devices` + internal push | Background / app tertutup. Detail: [notifications-fcm.md](./notifications-fcm.md) |
| GET | `/api/v1/communities/invite-candidates?q=` | Figma **Invite Members**: suggested + search **matched owners only** |
| POST | `/api/v1/communities/:id/invites` | `{ "user_ids": [11, 12] }` — hanya user yang sudah **match**; 201 `{ "invites" }` |
| GET | `/api/v1/communities/:id/invites?status=pending` | Staff; `{ "invites" }` |
| PATCH | `/api/v1/communities/:id/members/:userId` | Owner/admin; `{ "role": "moderator" }` (`admin` · `moderator` · `member`) |
| GET | `/api/v1/communities/invites` | Invitee: pending `{ "invites" }` (juga di home `pending_invites`) |
| GET | `/api/v1/communities/invites/:inviteId` | Invitee / inviter / staff |
| POST | `/api/v1/communities/invites/:inviteId/accept` | Invitee `{ "pet_ids": [1,2] }` wajib; join `active` |
| POST | `/api/v1/communities/invites/:inviteId/decline` | Invitee |

### Create body

```json
{
  "name": "Golden Retriever Lovers",
  "description": "...",
  "cover_url": "https://cdn.pawmble.id/uploads/<uuid>.jpg",
  "avatar_url": "https://cdn.pawmble.id/uploads/<uuid>.jpg",
  "pet_type": "dogs",
  "interests": ["Pet Care", "Pet Training"],
  "privacy": "public",
  "latitude": -6.2,
  "longitude": 106.8,
  "rules": [{ "title": "Be kind", "body": "no spam" }],
  "admin_user_ids": [11],
  "moderator_user_ids": [12, 13],
  "invite_user_ids": [23, 24],
  "pet_ids": [44, 45]
}
```

`name` + `pet_type` wajib. Creator jadi `owner` `active`. Bukan partnership → `403 partnership required`.  
`pet_ids` = pet owner yang masuk community (bisa banyak).  
`admin_user_ids` / `moderator_user_ids` = langsung member `active`; mereka dapat notifikasi `added_as_admin` / `added_as_moderator`.  
`invite_user_ids` = Figma **Send Invitations** (bisa kosong / Skip). Pending invite + notifikasi `community_invite`. Hanya owner pet yang sudah **match** dengan pet creator; selain itu `400 can only invite matched users`.

### Join / invite pilih pet (bisa multiple)

Kontrak lengkap (picker, list, detail member, error): [member-pets.md](./member-pets.md).

Join dan accept invite wajib `{ "pet_ids": [44, 45] }` (≥1, max 20, milik user). Satu user boleh banyak pet di community yang sama. List/detail member: `user` + `pets[]`.

Picker: social `GET /pets`. Detail: `GET /communities/:id/members/:userId`.

### Invite Members (Figma 11)

`GET /api/v1/communities/invite-candidates?q=sarah`

Tanpa `q` = **Suggested Pet Owners**. Dengan `q` filter nama user / nama pet / species. Hasil **bukan publik** — hanya user yang punya pet **matched** (belum unmatch) dengan pet caller.

```json
{
  "users": [
    {
      "user_id": 23,
      "full_name": "Sarah Jenkins",
      "profile_picture_url": "https://cdn.pawmble.id/s.jpg",
      "latitude": -6.2,
      "longitude": 106.8,
      "pet": { "id": 44, "name": "Max", "species": "Golden Retriever", "photo": "https://cdn.pawmble.id/max.jpg" }
    }
  ]
}
```

Kirim undangan: `POST /communities` `invite_user_ids` (create flow) atau `POST /communities/:id/invites` `{ "user_ids" }` (setelah community ada). User yang tidak match → `400 can only invite matched users`.

Invite accept/decline (invitee):

```json
{
  "code": "200",
  "status": "SUCCESS",
  "message": "Success",
  "data": {
    "invite": {
      "id": 9,
      "community_id": 1,
      "inviter_user_id": 19,
      "invitee_user_id": 23,
      "status": "accepted",
      "inviter": { "user_id": 19, "full_name": "Ayu", "profile_picture_url": "https://...", "latitude": -6.2, "longitude": 106.8 },
      "invitee": { "user_id": 23, "full_name": "Bimo" },
      "community": { "id": 1, "name": "Golden Retriever Club", "slug": "golden-retriever-club" },
      "membership": { "community_id": 1, "user_id": 23, "role": "member", "status": "active" }
    }
  }
}
```

`decline` sama, `status: "declined"`, tanpa `membership`. Skip invite jika target sudah member `active` atau sudah punya invite `pending`.

### PATCH body (semua opsional)

```json
{
  "name": "...",
  "description": "...",
  "cover_url": "...",
  "avatar_url": "...",
  "pet_type": "cats",
  "interests": ["indoor"],
  "privacy": "private",
  "latitude": -6.2,
  "longitude": 106.8
}
```

---

## 3. Composer + posts + discussion

Composer di home (Figma “Share something with your community…”):

`POST /api/v1/posts`

```json
{
  "community_id": 1,
  "body": "Share something with your community...",
  "media": [
    { "url": "https://cdn.pawmble.id/uploads/<uuid>.jpg", "media_type": "photo" }
  ],
  "hashtags": ["playdate", "golden"],
  "pet_ids": [3]
}
```

`community_id` wajib. `body` atau `media` wajib. `media_type`: `photo` · `video`. `duration_sec` opsional untuk video.

Sama isinya lewat `POST /api/v1/communities/:id/posts` (tanpa `community_id` di body).

| Method | Path | Notes |
|--------|------|--------|
| GET | `/api/v1/communities/:id/posts?filter=latest` | `latest` (default) · `popular` · `pinned` → `{ "posts" }` |
| POST | `/api/v1/communities/:id/posts` | 201 `{ "post" }` |
| GET | `/api/v1/posts/:id` | View Post Detail: `{ "data": { "post", "liked", "bookmarked" } }` |
| POST | `/api/v1/posts/:id/like` | 200 `{ "post" }` / liked flag di GET detail |
| DELETE | `/api/v1/posts/:id/like` | 200 `data: {}` |
| POST | `/api/v1/posts/:id/bookmark` | |
| DELETE | `/api/v1/posts/:id/bookmark` | 200 `data: {}` |
| POST | `/api/v1/posts/:id/comments` | `{ "body", "parent_id?" }` → 201 `{ "comment" }` |
| GET | `/api/v1/posts/:id/comments` | Flat `{ "comments" }` |
| GET | `/api/v1/posts/:id/discussion` | Open Discussion (threaded) |
| POST | `/api/v1/posts/:id/discussion` | Alias add comment |
| PATCH | `/api/v1/posts/:id` | Author atau staff; `{ "body"? , "media"? , "hashtags"? , "pet_ids"? }` |
| DELETE | `/api/v1/posts/:id` | Author atau staff |
| POST | `/api/v1/posts/:id/pin` | Staff |
| DELETE | `/api/v1/posts/:id/pin` | Staff; 200 `data: {}` |

### Open Discussion

`GET /api/v1/posts/:id/discussion`

```json
{
  "code": "200",
  "status": "SUCCESS",
  "message": "Success",
  "data": {
    "post": { "id": 88, "body": "...", "comment_count": 2 },
    "comment_count": 2,
    "comments": [
      {
        "id": 1,
        "post_id": 88,
        "author_user_id": 7,
        "author": { "user_id": 7, "full_name": "Ayu", "profile_picture_url": "https://...", "latitude": -6.2, "longitude": 106.8 },
        "body": "nice!",
        "replies": [
          { "id": 2, "parent_id": 1, "author_user_id": 8, "author": { "user_id": 8, "full_name": "Bimo" }, "body": "see you there", "replies": [] }
        ]
      }
    ]
  }
}
```

Reply: `POST .../discussion` `{ "body": "see you there", "parent_id": 1 }`.

---

## 4. Events & Activities

| Method | Path | Notes |
|--------|------|--------|
| GET | `/api/v1/communities/events` | Upcoming di komunitas saya → `{ "events" }` |
| GET | `/api/v1/communities/:id/events?filter=upcoming` | `upcoming` (default) atau `all` |
| POST | `/api/v1/communities/:id/events` | Staff; 201 `{ "event" }` |
| GET | `/api/v1/events/:id` | `{ "data": event }` |
| PATCH | `/api/v1/events/:id` | Staff; field opsional |
| DELETE | `/api/v1/events/:id` | Staff; 200 `data: {}` |
| POST | `/api/v1/events/:id/rsvp` | Member aktif |
| GET | `/api/v1/events/:id/rsvps?status=going` | Member aktif; `{ "rsvps": [{ ..., "user" }] }` |

### Create event

```json
{
  "title": "Morning park playdate",
  "description": "...",
  "cover_url": "https://cdn.pawmble.id/uploads/<uuid>.jpg",
  "location_name": "Taman Menteng",
  "latitude": -6.2,
  "longitude": 106.8,
  "starts_at": "2026-12-21T07:00:00Z",
  "ends_at": "2026-12-21T09:00:00Z",
  "capacity": 30
}
```

`title` + `starts_at` wajib. `capacity` `0` = unlimited. Creator otomatis RSVP `going`.

RSVP: `{ "status": "going" }` · `maybe` · `declined`. Event penuh (`going_count >= capacity`) → 400 `event is full`.

Response event (list/detail/RSVP) termasuk `community_name`, `going_count`, `my_rsvp`, `creator`.

---

## 5. Mobile flow (Figma Paw Communities)

1. Home → `GET /communities/home` (My Communities, Latest posts, Events preview)  
2. Composer → `POST /posts` + `community_id`  
3. Discover Explore → `GET /communities/discover` lalu join  
4. Search + trending chips → `GET /communities/search?q=`  
5. Create Community (partnership) → `GET /communities/invite-candidates` (match only) lalu `POST /communities` (`invite_user_ids` atau Skip)  
6. Open / Manage → `GET /communities/:id` (+ members/approve/reject/role jika staff; delete community jika owner). Private join: [join-requests.md](./join-requests.md)  
7. Events & Activities → `GET /communities/events` + RSVP + `GET /events/:id/rsvps`  
8. View Post Detail → `GET /posts/:id` (edit/hapus: `PATCH`/`DELETE /posts/:id`)  
9. Open Discussion → `GET /posts/:id/discussion`  
10. Invite (Figma) → staff `POST .../invites`; invitee `GET /communities/invites` lalu accept/decline  
11. PawTalk New Group → `POST /communities/:id/pawtalk/groups`  
12. Group Chat → WS `/ws/pawtalk` + `GET/POST /pawtalk/groups/:id/messages`  
13. Group Info / Edit / Exit → `GET`/`PATCH`/`POST .../leave`  
14. Media / Links / Docs → `GET /pawtalk/groups/:id/attachments?kind=media|links|docs`  

---

## 6. PawTalk / group chat

Group **di dalam komunitas** (bukan chat 1-1 `match` di social `:8080`). Semua member grup wajib member komunitas `active`. Hub realtime **in-memory** (satu replica). File: social `POST /api/v1/uploads` dulu, lalu kirim URL.

Limit: nama grup 80, deskripsi 500, body 4000, anggota 100, history default 50 / max 100.

| Method | Path | Figma |
|--------|------|--------|
| POST | `/api/v1/communities/:id/pawtalk/groups` | New Group |
| GET | `/api/v1/communities/:id/pawtalk/groups` | Grup saya di komunitas itu |
| GET | `/api/v1/pawtalk/groups` | Inbox semua grup (`unread_count`, `last_message`) |
| GET | `/api/v1/pawtalk/groups/:id` | Group Info |
| PATCH | `/api/v1/pawtalk/groups/:id` | Edit Group (`name` / `description` / `avatar_url`) — **owner grup** |
| POST | `/api/v1/pawtalk/groups/:id/leave` | Exit Group |
| — | leave/kick community | User otomatis keluar semua grup community itu; history tidak bisa dibuka lagi |
| POST | `/api/v1/pawtalk/groups/:id/members` | Tambah `{ "user_ids" }` — owner |
| DELETE | `/api/v1/pawtalk/groups/:id/members/:userId` | Kick (bukan owner grup) |
| GET | `/api/v1/pawtalk/groups/:id/messages` | Group Chat (`after_id`, `before_id`, `limit`) |
| POST | `/api/v1/pawtalk/groups/:id/messages` | Kirim + fan-out WS |
| POST | `/api/v1/pawtalk/groups/:id/read` | Mark read (set `last_read_message_id`) |
| GET | `/api/v1/pawtalk/groups/:id/attachments?kind=media` | `media` (image+video) · `links` · `docs` |

**Exit:** member biasa keluar. Owner + masih ada orang lain → ownership pindah ke member `joined_at` paling lama. Owner sendirian → grup soft-delete.

### New Group

`POST /api/v1/communities/:id/pawtalk/groups`

```json
{
  "name": "Weekend walkers",
  "description": "Saturday park",
  "avatar_url": "https://cdn.pawmble.id/uploads/g.jpg",
  "user_ids": [23, 24]
}
```

`name` wajib. `user_ids` harus member komunitas `active` (bukan pending). Creator = `owner`, lainnya `member`. **201**

```json
{
  "code": "201",
  "status": "SUCCESS",
  "message": "Created",
  "data": {
    "group": {
      "id": 4,
      "community_id": 1,
      "community_name": "Golden Retriever Club",
      "owner_user_id": 19,
      "name": "Weekend walkers",
      "description": "Saturday park",
      "avatar_url": "https://cdn.pawmble.id/uploads/g.jpg",
      "member_count": 3,
      "my_role": "owner",
      "owner": { "user_id": 19, "full_name": "Ayu", "profile_picture_url": "https://...", "latitude": -6.2, "longitude": 106.8 },
      "members": [
        {
          "user_id": 19,
          "role": "owner",
          "online": true,
          "user": { "user_id": 19, "full_name": "Ayu", "profile_picture_url": "https://..." }
        }
      ]
    }
  }
}
```

List inbox `GET /pawtalk/groups` → `data.groups[]` plus `unread_count`, `last_message: { id, type, body, sender_user_id, created_at }`.

### Group Chat — REST

`POST /api/v1/pawtalk/groups/:id/messages`

```json
{ "type": "text", "body": "see you at the park", "client_msg_id": "optional-uuid" }
```

```json
{ "type": "image", "media_url": "https://cdn.pawmble.id/uploads/p.jpg" }
```

```json
{ "type": "video", "media_url": "https://cdn.pawmble.id/uploads/v.mp4" }
```

```json
{ "type": "document", "media_url": "https://cdn.pawmble.id/uploads/rules.pdf", "file_name": "rules.pdf" }
```

```json
{ "type": "link", "link_url": "https://maps.google.com/...", "body": "meet here" }
```

`type` opsional: kalau ada `link_url` → `link`; `media_url` + ekstensi pdf/doc → `document`; `media_url` → `image`; else `text`. `client_msg_id` idempotent per grup.

**201** `data.message`:

```json
{
  "id": 88,
  "group_id": 4,
  "sender_user_id": 19,
  "type": "text",
  "body": "see you at the park",
  "client_msg_id": "optional-uuid",
  "created_at": "2026-12-22T07:40:00Z",
  "sender": { "user_id": 19, "full_name": "Ayu", "profile_picture_url": "https://..." }
}
```

History: `GET .../messages?after_id=<max_local_id>&limit=50` (delta, `id` naik). Tanpa `after_id`: batch terbaru, urutan lama→baru. `before_id` untuk scroll ke atas.

Attachments: `GET .../attachments?kind=media|links|docs` → `data.items` (bentuk sama `message`).

### WebSocket

```
ws://HOST:8083/api/v1/ws/pawtalk?access_token=<access_jwt>
wss://api-community.pawmble.id/api/v1/ws/pawtalk?access_token=<access_jwt>
```

Bearer di header juga diterima. Token invalid → event `error` `unauthorized` lalu tutup.

Connect: `{ "type": "hello", "user_id": 19 }`  
Keepalive: `{"type":"ping"}` → `{"type":"pong"}`.

| Client | fields |
|--------|--------|
| `send_message` (`send_text` alias) | `group_id`, `body`, optional `message_type`, `media_url`, `file_name`, `link_url`, `client_msg_id` |
| `mark_read` | `group_id` |
| `ping` | — |

| Server | payload |
|--------|---------|
| `message` | `group_id`, `message` (object sama REST), `client_msg_id` |
| `read` | `group_id`, `reader_user_id`, `read_at` RFC3339 |
| `group_updated` | `group_id`, `message` = Group Info JSON |
| `member_left` | `group_id`, `user_id` |
| `error` | `code` (`send_failed` · `read_failed` · `bad_request` · `unauthorized`) + `message_text` |

Contoh live:

```json
{ "type": "send_message", "group_id": 4, "body": "otw", "client_msg_id": "c-1" }
```

```json
{
  "type": "message",
  "group_id": 4,
  "client_msg_id": "c-1",
  "message": { "id": 89, "group_id": 4, "type": "text", "body": "otw", "sender_user_id": 19 }
}
```

**Local-first:** persist setiap `message` by `id`. Buka dari lokal. Reinstall: `GET /pawtalk/groups/:id/messages?after_id=<max_local_id>` lalu sambung WS. REST `POST .../messages` juga di-broadcast ke WS.

---

## Errors

Envelope (sukses & error): `{ "code": "200", "status": "SUCCESS", "message": "Success", "data": {} }`. Error: `status` = `ERROR`, `data` = `{}`.

| HTTP | Typical `message` |
|------|-------------------|
| 400 | `name is required`, `invalid pet_type`, `pet_ids is required`, `pet not found`, `too many pets`, `can only invite matched users`, `body or media required`, `community_id is required`, `invalid rsvp status`, `event is full`, `owner cannot leave`, `body is required`, `media_url is required`, `link_url is required`, `invalid message type`, `invalid kind`, `too many members`, `user is not an active community member`, `join request not found`, `join request is not pending` |
| 401 | `invalid or expired access token` |
| 403 | `partnership required`, `insufficient permissions`, `not a member`, `membership not active` |
| 404 | `community not found`, `post not found`, `event not found`, `group not found`, `invite not found`, `member not found` |

---

## Health

Tanpa auth.

| Method | Path |
|--------|------|
| GET | `/healthz` |
| GET | `/healthz/readiness` |

---

## Env (ops)

```env
PORT=8083
SOCIAL_BASE_URL=http://HOST:8080
INTERNAL_SERVICE_TOKEN=...   # sama dengan social (JWT introspect)

# Community MySQL
DB_HOST=...
DB_PORT=3306
DB_USER=...
DB_PASSWORD=...
DB_NAME=pawmble_community

# Social MySQL (users). Boleh host berbeda saat scale-out.
# Host/user/password kosong → pakai DB_*.
SOCIAL_DB_HOST=...
SOCIAL_DB_PORT=3306
SOCIAL_DB_USER=...
SOCIAL_DB_PASSWORD=...
SOCIAL_DB_NAME=pawmble_db
```

Lokal: `cp .env.example .env` lalu `go run .` atau `bash docker-dev.sh` (rebuild container API saja; MySQL host tidak di-compose-down). Health: `GET /healthz` dan `GET /healthz/readiness` (kedua DB).
