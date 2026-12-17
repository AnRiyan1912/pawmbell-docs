# Community (`pawmble-community`) — `:8083`

Communities, members, invites, feed posts (like / comment / bookmark / pin).

Base URL: `http://HOST:8083`  
Prefix API: `/api/v1`  
Auth: `Authorization: Bearer <access_token>` (introspect ke social + `is_partnership`)

Group chat realtime = **fase 2** (belum di API MVP).

---

## Rules

- **Hanya Partnership** (`is_partnership=true` di social) boleh `POST /communities`.  
- User biasa: discover, join, leave, post (member aktif), like/comment/bookmark.  
- Private: join → `pending` sampai di-approve admin/mod/owner.  
- Media: upload dulu ke social `POST /api/v1/uploads`, lalu kirim URL.

Partnership di-set di social (internal):

```http
POST http://HOST:8080/api/v1/internal/users/:userId/partnership
X-Internal-Token: ...
{ "is_partnership": true }
```

---

## Community APIs

| Method | Path | Notes |
|--------|------|--------|
| GET | `/communities/home` | My communities (+ stub feed) |
| GET | `/communities/discover` | `section`, `lat`, `lng`, `radius_km`, filters |
| GET | `/communities/search` | `q` + filters |
| GET | `/communities/mine` | |
| POST | `/communities` | **Partnership only** → 403 jika bukan |
| GET | `/communities/:id` | Detail + membership status |
| PATCH | `/communities/:id` | Owner/admin |
| POST | `/communities/:id/join` | Public active / private pending |
| POST | `/communities/:id/leave` | Owner tidak boleh leave |
| GET | `/communities/:id/members` | `role`, `q` |
| DELETE | `/communities/:id/members/:userId` | Staff remove |
| POST | `/communities/:id/members/:userId/approve` | Approve pending |
| POST | `/communities/:id/invites` | `{ "user_ids": [1,2] }` |

### Create body

```json
{
  "name": "Golden Retriever Lovers",
  "description": "...",
  "cover_url": "https://drive.google.com/uc?export=view&id=...",
  "avatar_url": "https://...",
  "pet_type": "dogs",
  "interests": ["Pet Care", "Pet Training"],
  "privacy": "public",
  "latitude": -6.2,
  "longitude": 106.8,
  "rules": [{ "title": "Be kind", "body": "..." }],
  "admin_user_ids": [11],
  "moderator_user_ids": [12, 13]
}
```

`pet_type`: `dogs` | `cats` | `rabbits` | `birds` | `other`  
`privacy`: `public` | `private`

---

## Post / feed APIs

| Method | Path | Notes |
|--------|------|--------|
| GET | `/communities/:id/posts?filter=latest\|popular\|pinned` | |
| POST | `/communities/:id/posts` | Member aktif; media/hashtags/pet_ids |
| GET | `/posts/:id` | |
| POST/DELETE | `/posts/:id/like` | |
| POST/DELETE | `/posts/:id/bookmark` | |
| POST | `/posts/:id/comments` | `{ "body": "..." }` |
| GET | `/posts/:id/comments` | |
| POST/DELETE | `/posts/:id/pin` | Admin/mod/owner |

---

## Mobile flow

1. Home → `GET /communities/home`  
2. Explore → discover/search + join  
3. Partnership → create wizard → `POST /communities`  
4. Detail → feed filters + post create  
5. Members → list / invite / remove / approve  

---

## Health

`GET /healthz`

---

## Env (ops)

```env
SOCIAL_BASE_URL=http://HOST:8080
INTERNAL_SERVICE_TOKEN=...   # sama dengan social
```
