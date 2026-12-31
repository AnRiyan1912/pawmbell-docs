# Handoff FE Mobile (Pawmble)

Untuk tim Flutter. Backend Alert + scan static APK `app-release.apk` (`id.pawmble.app` 1.0.0 / 24).  
MobSF GUI tidak jalan di mesin scan (Docker daemon off); hasil di bawah setara static MobSF.

Dokumen API: [README.md](./README.md) · Alert: [alert/README.md](./alert/README.md).

---

## 1. Base URL produksi (jangan `127.0.0.1`)

| Service | Base URL | Prefix |
|---------|----------|--------|
| Social (login, upload, feed, match chat) | `https://api.pawmble.id` | `/api/v1` |
| Community + PawTalk | `https://api-community.pawmble.id` | `/api/v1` |
| Kind | `https://api-kind.pawmble.id` | `/api/v1` |
| Alert | `https://api-alert.pawmble.id` | `/api/v1` |
| CDN foto | `https://cdn.pawmble.id` | |

Android emulator ke **laptop**: `http://10.0.2.2:PORT` — **bukan** `127.0.0.1` (itu emulator sendiri). iOS simulator / Chrome: `127.0.0.1` OK. Release store **hanya** HTTPS domain di atas.

Nearby Alert dummy ada di **Jakarta**. Koordinat default emulator Google (`37.42, -122.08`) + `radius_km=5` akan **kosong**. Tes: `lat=-6.2088&lng=106.8456&radius_km=20`.

---

## 2. Paw Alert — nomor HP owner (Mas Andre)

**Masalah:** `GET /api/v1/alerts/:id` owner tidak lihat nomor di field yang UI bind.

**Penyebab:** nomor cuma di `reporter.phone_number`. `alert.phone` / `alert.contact_phone` dikosongkan.

**Perbaikan backend (deploy Alert dulu):** detail + `/alerts/mine` kirim:

```json
"alert": {
  "is_owner": true,
  "phone": "+62898…",
  "contact_phone": "+62898…",
  "reporter": { "phone_number": "+62898…" }
}
```

Fallback: `contact_phone` form → kalau kosong, nomor akun social.

**FE:**

- Owner: tampilkan `data.alert.phone` (atau `contact_phone`). Jangan andalkan `reporter` saja.
- Nearby **tetap tanpa** `phone` (sengaja). Call orang lain: `GET /api/v1/alerts/:id/contact` → `{ "phone" }` lalu `tel:` / `wa.me`.
- Chat finder–owner: REST Alert `/alerts/:id/chats` + poll messages — **bukan** WS match.

Sampai Alert di-deploy, produksi `api-alert.pawmble.id` masih payload lama.

---

## 3. WebSocket — **jangan hapus** `access_token` query

Alert **tidak punya** WS.

| Chat | URL | Auth |
|------|-----|------|
| Match 1-1 | `wss://api.pawmble.id/api/v1/ws/chat?access_token=<jwt>` | query **dan/atau** `Authorization: Bearer` |
| PawTalk grup | `wss://HOST-community/api/v1/ws/pawtalk?access_token=<jwt>` | sama |

Backend **sudah** baca header Bearer. Banyak client Flutter **tidak bisa** kirim header di handshake WS. Kalau `queryParameters: {'access_token': token}` dihapus, chat putus.

**Keputusan:** biarkan query. Header boleh ditambah, query jangan di-drop sebelum lolos tes iOS + Android (header-only).

---

## 4. Scan security APK release → kerjaan FE

| Severity | Temuan | Aksi FE |
|----------|--------|---------|
| Medium | `libapp.so` tidak obfuscate (path Dart, `access_token`, class name) | Build: `flutter build apk --release --obfuscate --split-debug-info=build/symbols` (simpan symbols, jangan ke store) |
| Medium | URL dev di binary: `http://127.0.0.1:8080/8083/8084/8085`, `10.0.2.2` | `kReleaseMode` / flavor: production hanya `https://api*.pawmble.id`. Dev URL jangan masuk release |
| Low–Med | File `assets/flutter_assets/.env` ikut APK | Isi sekarang cuma URL publik. Tetap pindah ke `--dart-define` / `--dart-define-from-file`. Jangan taruh secret di `.env` yang di-asset |
| Low | Belum SSL/SPKI pinning | Opsional: pin di Dio untuk `api.pawmble.id`, `api-community`, `api-kind`, `api-alert`, `cdn.pawmble.id`. Siapkan rotasi sertifikat |
| Low | `READ/WRITE_EXTERNAL_STORAGE` (targetSdk 36) | Cek plugin; hapus kalau tidak dipakai |
| Info | `allowBackup=false`, cleartext **off**, target 36 | Pertahankan |
| Info | AdMob / `AIza…` di resources | Normal; restrict key di Google Cloud ke package `id.pawmble.app` + SHA-256 signer |

NSC: `cleartextTrafficPermitted=false`. Trust user CA hanya di `debug-overrides` (tidak aktif di release).

---

## 5. Checklist rilis Flutter

1. Base URL production = tabel §1. Bukan localhost.
2. Login ulang token (TTL access ~15 menit).
3. Alert owner: `alert.phone` setelah deploy Alert.
4. WS: tetap `?access_token=`.
5. `--obfuscate --split-debug-info=…`
6. Tidak ada `.env` ber-secret di assets.
7. Nearby Alert tes koordinat Jakarta, bukan pin emulator US.
8. Foto: upload social `POST /uploads` dulu, kirim URL.

---

## 6. Bukan kerjaan FE

- Deploy `pawmble-alert` (nomor HP).
- FCM / MySQL / R2 server.
- Scan log `Cannot GET /.env` di Alert = scanner internet, bukan bug app.
