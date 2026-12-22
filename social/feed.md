# Social feed (`backend-app`) — pet posts

Feed **per pet** di social (`:8080`): post foto/video, like, comment (teks + gambar + video + reply), recommend ke match.

Base: `http://HOST:8080/api/v1`  
Auth: `Authorization: Bearer <access_token>`  
Envelope: `{ "code", "status", "message", "data" }` — payload di `data`.

Pet `:id` harus milik user dan `APPROVED`. Belum verifikasi → `403 pet is not verified yet`. Post hanya terlihat jika author = pet itu atau **matched** (belum unmatch). Blocked → post/comment disembunyikan; like/comment/recommend → `403 you cannot interact with this pet`.

Media: multipart langsung ke endpoint feed/comment, **atau** upload dulu `POST /api/v1/uploads` lalu kirim `photo_url` / `video_url` di comment.

---

## Endpoints

| Method | Path | Notes |
|--------|------|--------|
| GET | `/pets/:id/feed` | Timeline. Query `limit` (default 10, max 30), `before_id`, `scope` |
| POST | `/pets/:id/feed` | Buat post — **multipart**, body limit **50 MB** |
| PUT | `/pets/:id/feed/:postId` | Edit post sendiri — multipart 50 MB |
| DELETE | `/pets/:id/feed/:postId` | Soft-delete post sendiri |
| POST | `/pets/:id/feed/:postId/like` | Like (idempotent) |
| DELETE | `/pets/:id/feed/:postId/like` | Unlike |
| GET | `/pets/:id/feed/:postId/comments` | Comment threaded |
| POST | `/pets/:id/feed/:postId/comments` | Comment JSON atau multipart foto/video (50 MB) |
| POST | `/pets/:id/feed/:postId/recommend` | Recommend ke pet matched |
| GET | `/feed/posts/:postId` | Detail + `viewer_pet` (deep link notifikasi) |

`scope`: `all` (default, own + matched) · `mine` · `recommended` (post yang di-recommend **ke** pet ini).

---

## Item post

```json
{
  "id": 5,
  "body": "Beach day!",
  "photos": ["https://cdn.pawmble.id/uploads/x.jpg"],
  "videos": ["https://cdn.pawmble.id/uploads/v.mp4"],
  "created_at": "2026-12-22T08:00:00Z",
  "author": {
    "id": 22,
    "name": "Amaw",
    "photo": "https://cdn.pawmble.id/uploads/a.jpg",
    "owner_id": 30,
    "owner_name": "Randy"
  },
  "like_count": 2,
  "comment_count": 1,
  "recommend_count": 0,
  "liked_by_me": true,
  "recommended_by_me": false
}
```

`photos` / `videos` selalu array (bisa `[]`). `liked_by_me` / `recommended_by_me` relatif ke pet `:id`.

---

## List

`GET /pets/:id/feed?limit=10&before_id=40&scope=all`

**200** `data`: `{ "has_more", "posts": [...], "post_quota"? }`.

Quota hanya untuk **buat** post. Edit / hapus / like / comment / recommend tidak kena limit.

---

## Buat / edit post (foto + video)

`POST /pets/:id/feed` — `multipart/form-data`

| Field | Type | Notes |
|-------|------|--------|
| `body` | text | Opsional; max 1000 karakter |
| `photos` | file[] | 0–4, JPEG/PNG/WEBP, max **1 MB**/file |
| `videos` atau `video` | file | 0–1, MP4/WEBM/MOV, max **40 MB** |

Minimal satu: teks, foto, atau video.  
`400 post must have text, a photo, or a video` · `maximum 4 photos allowed` · `maximum 1 video allowed`.

**201** `data.post` (counts 0).

`PUT /pets/:id/feed/:postId` — ganti seluruh konten:

| Field | Notes |
|-------|--------|
| `body` | Teks baru (kosong = hapus teks) |
| `keep_photos` | JSON array URL foto yang **dipertahankan** |
| `keep_videos` | JSON array URL video yang **dipertahankan** |
| `photos` / `videos` | File baru (aturan sama POST) |

Hasil kosong (tanpa teks/foto/video) → `400 post cannot be empty`.

---

## Comment (teks + gambar + video + reply)

`GET /pets/:id/feed/:postId/comments` — oldest first, **satu tingkat reply**.

```json
{
  "comments": [
    {
      "id": 1,
      "parent_id": null,
      "body": "cute!",
      "photo": "",
      "video": "",
      "created_at": "2026-12-22T08:01:00Z",
      "author": { "id": 22, "name": "Amaw", "photo": "...", "owner_id": 30, "owner_name": "Randy" },
      "replies": [
        {
          "id": 2,
          "parent_id": 1,
          "body": "",
          "photo": "https://cdn.pawmble.id/uploads/c.jpg",
          "video": "",
          "created_at": "2026-12-22T08:02:00Z",
          "author": { "id": 31, "name": "Milo", "photo": "...", "owner_id": 7, "owner_name": "Ayu" },
          "replies": []
        }
      ]
    }
  ]
}
```

`POST /pets/:id/feed/:postId/comments` — JSON **atau** `multipart/form-data` (body limit **50 MB**).

| Field | JSON | Multipart | Notes |
|-------|------|-----------|--------|
| `body` | string | text | Opsional; max **500** karakter |
| `parent_id` | number | text | Reply ke comment **root** di post yang sama |
| `photo_url` | string | text | URL foto yang sudah di-upload (`POST /uploads`) |
| `video_url` | string | text | URL video yang sudah di-upload |
| `photo` / `image` | — | file | 0–1, JPEG/PNG/WEBP, max **1 MB** |
| `video` / `videos` | — | file | 0–1, MP4/WEBM/MOV, max **40 MB** |

Wajib salah satu: `body` / foto / video. Max 1 foto dan 1 video.  
`parent_id` harus comment root. Reply-of-reply → `400 replies cannot be nested further`.  
Tanpa teks, foto, dan video → `400 comment is required`.  
>1 foto → `400 maximum 1 photo allowed`. >1 video → `400 maximum 1 video allowed`.

**JSON contoh**

```json
{
  "body": "cute!",
  "parent_id": 1,
  "photo_url": "https://cdn.pawmble.id/uploads/c.jpg",
  "video_url": ""
}
```

**201** `data.comment` (bentuk item GET, tanpa nested `replies`):

```json
{
  "id": 3,
  "parent_id": 1,
  "body": "cute!",
  "photo": "https://cdn.pawmble.id/uploads/c.jpg",
  "video": "",
  "created_at": "2026-12-22T08:03:00Z",
  "author": { "id": 22, "name": "Amaw", "photo": "...", "owner_id": 30, "owner_name": "Randy" }
}
```

Notifikasi ke owner post: preview = teks; kalau kosong + ada video → `"Video"`; kalau hanya foto → `"Photo"`.

Migrasi: `feed_comments.video` di-`ADD COLUMN` jika belum ada (row lama `NULL`/`""`).

---

## Recommend

Kirim post ke pet yang sudah **match** dengan `:id`.

`POST /pets/:id/feed/:postId/recommend`

```json
{ "pet_ids": [31, 32] }
```

Max 20 id. Bukan match → `400 can only recommend to matched pets`. Idempotent per `(post, from_pet, to_pet)`.

**200** `data`: `{ "recommended", "created", "recommend_count", "recommended_by_me" }`.

Penerima:

1. Notifikasi type `RECOMMEND` / push `recommend`
2. Timeline `GET /pets/:toPetId/feed?scope=recommended`

---

## Like

`POST` / `DELETE` `.../like` → `{ "liked", "like_count" }`. Satu like per pet per post.

---

## Deep link

`GET /feed/posts/:postId` — tanpa `:id` pet. Server pilih `viewer_pet` (post milik pet user, atau pet user yang match dengan author). Pakai `viewer_pet.id` untuk like / comment / recommend.

---

## Errors

| HTTP | Typical `message` |
|------|-------------------|
| 400 | `post must have text, a photo, or a video`, `maximum 4 photos allowed`, `maximum 1 photo allowed`, `maximum 1 video allowed`, `comment is required`, `comment is too long`, `parent comment not found`, `replies cannot be nested further`, `pet_ids is required`, `can only recommend to matched pets` |
| 401 | `invalid or expired access token` |
| 403 | `pet is not verified yet`, `you cannot interact with this pet` |
| 404 | `pet not found`, `post not found` |
| 413 | body terlalu besar (create/update/comment multipart max 50 MB) |
| 415 | HEIC / format bukan JPEG PNG WEBP (foto) atau MP4 WEBM MOV (video) |
| 429 | `post limit reached, please try again later` (`Retry-After`) |

---

## Flow mobile

1. Timeline `GET /pets/:id/feed`  
2. Composer multipart `POST /pets/:id/feed` (`photos` dan/atau `videos`)  
3. Like `POST .../like`  
4. Comment: JSON teks, atau multipart + `photo` / `video`  
5. Reply: `parent_id` comment root  
6. Recommend: `POST .../recommend` `{ "pet_ids" }` dari daftar match  
7. Filter “direkomendasikan ke saya”: `scope=recommended`
