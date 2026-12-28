# Community member pets (pilih pet saat join / invite)

Saat user **join** community atau **accept invite**, app harus menampilkan picker pet milik user. Bukan pilih satu: **satu user boleh enroll banyak pet** ke community yang sama. List member dan detail member menampilkan **profile user + pet yang dipilih** (1 item jika satu pet, n item jika banyak).

Kontrak umum: [README.md](./README.md).  
Join private + approve staff: [join-requests.md](./join-requests.md).

| | |
|--|--|
| Base URL | `http://HOST:8083` · prod `https://api-community.pawmble.id` |
| Prefix | `/api/v1` |
| Auth | `Authorization: Bearer <access_token>` |
| Envelope | `{ "code", "status", "message", "data" }` |

Relasi disimpan di `community_member_pets` (community + user + pet). Membership tetap **satu baris per user** di `community_members`; pet adalah many-to-many.

Picker pet **bukan** endpoint community. Ambil daftar pet milik user dari social: `GET /api/v1/pets` (`backend-app` `:8080`).

---

## Rules

| Aksi | Hasil |
|------|--------|
| Join public / private | Body `{ "pet_ids": [...] }` **wajib** ≥1 pet milik user. Duplikat di-skip. Max **20**. |
| Join public | Membership `active` + pet tersimpan. |
| Join private | Membership `pending` + pet tersimpan. Staff lihat pet di join-request / member pending. |
| Join ulang saat masih `pending` | Membership sama; **pet diganti** sesuai `pet_ids` baru. Tidak dobel notifikasi. |
| Join ulang saat sudah `active` | Idempotent: membership dikembalikan, **pet tidak diubah**. |
| Invite (staff) | Hanya `{ "user_ids" }`. Pet **belum** dipilih. |
| Accept invite | Invitee kirim `{ "pet_ids" }` wajib. Join langsung `active` + pet tersimpan. |
| Create community | Owner boleh kirim `pet_ids` (opsional). Kalau diisi, harus milik creator. |
| Leave / kick | Baris member + semua pet-nya di community itu dihapus. |
| List / detail member | `pets[]` = pet yang di-enroll ke community ini, bukan semua pet user. |

Satu membership = satu user. Banyak pet ≠ banyak member.

---

## Flow mobile

### Join (public atau private)

1. User tap Join.
2. App load pet milik user: social `GET /api/v1/pets`.
3. Multi-select (boleh 1, boleh banyak) → `POST /communities/:id/join` `{ "pet_ids": [44, 45] }`.
4. Public → masuk community. Private → “Menunggu persetujuan” ([join-requests.md](./join-requests.md)).

### Accept invite

1. Inbox / home `pending_invites` → buka invite.
2. Picker pet (sama seperti join).
3. `POST /communities/invites/:inviteId/accept` `{ "pet_ids": [44] }`.
4. Langsung `active`. Decline tidak butuh pet.

### List member → detail

1. `GET /communities/:id/members` — tiap item punya `user` + `pets`.
2. Tap member → `GET /communities/:id/members/:userId`.
3. Layar detail: profile (`user.full_name`, `profile_picture_url`, …) lalu daftar pet (`pets`). Satu pet → satu kartu; banyak → list.

Caller harus sudah jadi member community itu. Member `pending` hanya terlihat staff.

---

## Endpoints

| Method | Path | Siapa | Notes |
|--------|------|--------|--------|
| GET | social `/pets` | User login | Sumber picker. Community tidak list pet user. |
| POST | `/communities/:id/join` | User login | `{ "pet_ids": [1,2] }` wajib |
| POST | `/communities/invites/:inviteId/accept` | Invitee | `{ "pet_ids": [1,2] }` wajib; status `active` |
| GET | `/communities/:id/members` | Login | Default `status=active`. Tiap member: `user` + `pets[]` |
| GET | `/communities/:id/members/:userId` | Member community | Detail: profile + `pets[]` |
| GET | `/communities/:id/join-requests` | Staff | Pending; tiap request ada `user` + `pets[]` |
| GET | `/communities/join-requests` | Staff | Sama, lintas community yang dikelola |
| POST | `/communities` | Partnership | `pet_ids` owner **opsional** |

---

## Object `pets[]`

```json
{
  "id": 44,
  "name": "Max",
  "species": "Golden Retriever",
  "photo": "https://cdn.pawmble.id/uploads/p.jpg"
}
```

| Field | Isi |
|-------|-----|
| `id` | Pet ID di social |
| `name` | Nama pet |
| `species` | Species / breed dari social |
| `photo` | Foto pertama pet (string; kosong jika tidak ada) |

Array selalu `[]`, bukan `null`. Urutan = urutan `pet_ids` yang tersimpan.

---

## Join

`POST /api/v1/communities/:id/join`

```json
{ "pet_ids": [44, 45] }
```

Satu pet:

```json
{ "pet_ids": [44] }
```

**200** (envelope `data`):

```json
{
  "membership": {
    "id": 41,
    "community_id": 2,
    "user_id": 23,
    "role": "member",
    "status": "active",
    "joined_at": "2026-12-25T07:10:00Z"
  }
}
```

Private: `status` = `pending`. Response membership **tidak** mengulang `pets`; pet tampil di list/detail member dan join-request.

---

## Accept invite

`POST /api/v1/communities/invites/:inviteId/accept`

```json
{ "pet_ids": [44, 45] }
```

Staff invite tetap:

`POST /api/v1/communities/:id/invites`

```json
{ "user_ids": [23, 24] }
```

---

## List members

`GET /api/v1/communities/:id/members`

Query: `role`, `q`, `status` (default `active`; `pending` hanya staff).

```json
{
  "code": "200",
  "status": "SUCCESS",
  "message": "Success",
  "data": {
    "members": [
      {
        "id": 10,
        "community_id": 2,
        "user_id": 1,
        "role": "owner",
        "status": "active",
        "joined_at": "2026-12-20T08:00:00Z",
        "online": true,
        "user": {
          "user_id": 1,
          "full_name": "Truecuks",
          "profile_picture_url": "https://cdn.pawmble.id/uploads/u.jpg",
          "latitude": -6.2,
          "longitude": 106.8
        },
        "pets": [
          { "id": 10, "name": "Coco", "species": "Poodle", "photo": "https://..." },
          { "id": 11, "name": "Milo", "species": "Beagle", "photo": "https://..." }
        ]
      },
      {
        "id": 41,
        "community_id": 2,
        "user_id": 23,
        "role": "member",
        "status": "active",
        "joined_at": "2026-12-25T07:10:00Z",
        "online": false,
        "user": {
          "user_id": 23,
          "full_name": "Sarah Jenkins",
          "profile_picture_url": "https://cdn.pawmble.id/uploads/s.jpg"
        },
        "pets": [
          { "id": 44, "name": "Max", "species": "Golden Retriever", "photo": "https://..." }
        ]
      }
    ]
  }
}
```

---

## Detail member

`GET /api/v1/communities/:id/members/:userId`

Tap dari list. `userId` = social user id, bukan membership id.

**200**

```json
{
  "code": "200",
  "status": "SUCCESS",
  "message": "Success",
  "data": {
    "member": {
      "id": 41,
      "community_id": 2,
      "user_id": 23,
      "role": "member",
      "status": "active",
      "joined_at": "2026-12-25T07:10:00Z",
      "online": true,
      "user": {
        "user_id": 23,
        "full_name": "Sarah Jenkins",
        "profile_picture_url": "https://cdn.pawmble.id/uploads/s.jpg",
        "latitude": -6.2,
        "longitude": 106.8
      },
      "pets": [
        { "id": 44, "name": "Max", "species": "Golden Retriever", "photo": "https://..." },
        { "id": 45, "name": "Luna", "species": "Corgi", "photo": "https://..." }
      ]
    }
  }
}
```

| Kondisi | HTTP |
|---------|------|
| Bukan member community (caller) | `403 insufficient permissions` |
| Target bukan member / pending tapi caller bukan staff | `404 member not found` |
| `userId` invalid | `400 invalid user id` |

---

## Join requests (staff)

`GET /api/v1/communities/:id/join-requests` dan `GET /api/v1/communities/join-requests` menyertakan `pets[]` per pemohon (pet yang dipilih saat join).

```json
{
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
        { "id": 44, "name": "Max", "species": "Golden Retriever", "photo": "https://..." },
        { "id": 45, "name": "Luna", "species": "Corgi", "photo": "https://..." }
      ]
    }
  ]
}
```

Approve/reject tidak mengubah `pet_ids`. Pet tetap yang dipilih pemohon.

---

## Create (owner)

`POST /api/v1/communities` — `pet_ids` opsional.

```json
{
  "name": "Golden Retriever Lovers",
  "pet_type": "dogs",
  "privacy": "public",
  "pet_ids": [44, 45]
}
```

Kosong / tidak dikirim → owner masuk tanpa baris pet (list/detail `pets: []`) sampai diisi lewat alur lain. Kalau diisi, validasi sama: milik creator, max 20.

---

## Errors

| HTTP | `message` | Kapan |
|------|-----------|--------|
| 400 | `pet_ids is required` | Join / accept tanpa pet (kosong, `[]`, atau semua id `0`) |
| 400 | `pet not found` | Ada id yang bukan milik user / pet sudah dihapus |
| 400 | `too many pets` | Lebih dari 20 id unik |
| 400 | `can only invite matched users` | Invite user yang belum match (bukan soal pet picker) |
| 403 | `insufficient permissions` | List pending / detail pending tanpa staff; GetMember tanpa membership |
| 404 | `member not found` | User target bukan member (atau pending disembunyikan dari non-staff) |

---

## FE checklist

- [ ] Join: jangan kirim body kosong; tampilkan multi-select pet dulu.
- [ ] Accept invite: picker yang sama; Decline tanpa picker.
- [ ] List member: tampilkan avatar user + chip/thumbnail pet (`pets.length` 1 atau n).
- [ ] Detail member: section profile lalu section pets (map `pets`, jangan hardcode 1 pet).
- [ ] Join-request staff: tampilkan pet pemohon sebelum approve.
- [ ] Jangan anggap 1 pet = 1 member.
