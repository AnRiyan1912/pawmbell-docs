# Community (`pawmble-community`) — `:8083`

Communities, members, invites, feed posts, events, discussion.

Base URL: `http://HOST:8083`  
Prefix API: `/api/v1` (kecuali health)  
Auth: `Authorization: Bearer <access_token>` (introspect ke social)

Setiap request yang lolos auth menandai user **online** (±5 menit). Tidak ada endpoint presence terpisah.

Group chat realtime (PawTalk) **belum** di API ini.

Media: upload dulu ke social `POST /api/v1/uploads`, lalu kirim URL (`cover_url`, `avatar_url`, `media[].url`).

---

## Rules

| Aksi | Siapa |
|------|--------|
| `POST /communities` | **Partnership only** (`is_partnership=true` di social) |
| Join public | Langsung `active` |
| Join private | `pending` sampai approve owner/admin/mod |
| Post, comment, discussion, RSVP | Member `active` |
| Pin post, create/update/delete event, invite, remove member | Owner / admin / moderator |
| `PATCH /communities/:id`, approve pending | Owner / admin |
| Leave | Bukan owner |

Role: `owner` · `admin` · `moderator` · `member`  
Status member: `active` · `pending`  
`pet_type`: `dogs` · `cats` · `rabbits` · `birds` · `other`  
`privacy`: `public` · `private`

---

## 1. Home / discover / search

### Home

`GET /api/v1/communities/home`

```json
{
  "status": 200,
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
        "my_rsvp": "going"
      }
    ]
  }
}
```

`new_posts_count` = post 24 jam terakhir. `online` = ada member last seen ≤ 5 menit.

### Mine

`GET /api/v1/communities/mine` → `{ "status": 200, "communities": [ /* CommunityCard sama home */ ] }`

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

```json
{
  "status": 200,
  "data": {
    "popular": [],
    "recommended": [],
    "nearby": [{ "community": {}, "distance_km": 1.2 }],
    "new": [],
    "trending": ["cats", "goldenretriever"]
  }
}
```

### Search

`GET /api/v1/communities/search?q=Golden&pet_type=dogs&sort=members`

```json
{
  "status": 200,
  "count": 1,
  "communities": [],
  "trending": ["cats", "goldenretriever"]
}
```

`trending` dari hashtag post (bisa terisi meski `q` kosong — untuk chip di layar search).

---

## 2. Community CRUD + members

| Method | Path | Notes |
|--------|------|--------|
| POST | `/api/v1/communities` | Partnership only; 201 `{ "community" }`; bukan partner → 403 `partnership required` |
| GET | `/api/v1/communities/:id` | `{ "data": { community, membership_role, membership_status, pending_count, online_count, online } }` |
| PATCH | `/api/v1/communities/:id` | Owner/admin; field opsional |
| POST | `/api/v1/communities/:id/join` | `{ "membership" }` |
| POST | `/api/v1/communities/:id/leave` | 204; owner → 400 `owner cannot leave` |
| GET | `/api/v1/communities/:id/members?role=admin&q=12` | `{ "members": [{ ..., "online": true }] }` |
| DELETE | `/api/v1/communities/:id/members/:userId` | Staff; 204 |
| POST | `/api/v1/communities/:id/members/:userId/approve` | `{ "membership" }` |
| POST | `/api/v1/communities/:id/invites` | `{ "user_ids": [11, 12] }` → 201 `{ "invites" }` |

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
  "moderator_user_ids": [12, 13]
}
```

`name` + `pet_type` wajib. Creator jadi `owner` `active`.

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
| POST | `/api/v1/posts/:id/like` | `{ "status": 200 }` |
| DELETE | `/api/v1/posts/:id/like` | 204 |
| POST | `/api/v1/posts/:id/bookmark` | |
| DELETE | `/api/v1/posts/:id/bookmark` | 204 |
| POST | `/api/v1/posts/:id/comments` | `{ "body", "parent_id?" }` → 201 `{ "comment" }` |
| GET | `/api/v1/posts/:id/comments` | Flat `{ "comments" }` |
| GET | `/api/v1/posts/:id/discussion` | Open Discussion (threaded) |
| POST | `/api/v1/posts/:id/discussion` | Alias add comment |
| POST | `/api/v1/posts/:id/pin` | Staff |
| DELETE | `/api/v1/posts/:id/pin` | Staff; 204 |

### Open Discussion

`GET /api/v1/posts/:id/discussion`

```json
{
  "status": 200,
  "data": {
    "post": { "id": 88, "body": "...", "comment_count": 2 },
    "comment_count": 2,
    "comments": [
      {
        "id": 1,
        "post_id": 88,
        "author_user_id": 7,
        "body": "nice!",
        "replies": [
          { "id": 2, "parent_id": 1, "author_user_id": 8, "body": "see you there", "replies": [] }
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
| DELETE | `/api/v1/events/:id` | Staff; 204 |
| POST | `/api/v1/events/:id/rsvp` | Member aktif |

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

Response event (list/detail/RSVP) termasuk `community_name`, `going_count`, `my_rsvp`.

---

## 5. Mobile flow (Figma Paw Communities)

1. Home → `GET /communities/home` (My Communities, Latest posts, Events preview)  
2. Composer → `POST /posts` + `community_id`  
3. Discover Explore → `GET /communities/discover` lalu join  
4. Search + trending chips → `GET /communities/search?q=`  
5. Create Community (partnership) → `POST /communities`  
6. Open / Manage → `GET /communities/:id` (+ members/approve jika admin)  
7. Events & Activities → `GET /communities/events` + RSVP  
8. View Post Detail → `GET /posts/:id`  
9. Open Discussion → `GET /posts/:id/discussion`  

---

## Errors

Envelope error: `{ "status": <code>, "message": "..." }`

| HTTP | Typical `message` |
|------|-------------------|
| 400 | `name is required`, `invalid pet_type`, `body or media required`, `community_id is required`, `invalid rsvp status`, `event is full`, `owner cannot leave` |
| 401 | `invalid or expired access token` |
| 403 | `partnership required`, `insufficient permissions`, `not a member` |
| 404 | `community not found`, `post not found`, `event not found` |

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
SOCIAL_BASE_URL=http://HOST:8080
INTERNAL_SERVICE_TOKEN=...   # sama dengan social
```
