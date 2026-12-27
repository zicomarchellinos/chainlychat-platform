# ChainlyChat

Chat, grup, saluran, status, panggilan, kirim saldo ChainlyBank & poin di chat,
Cari Teman Virtual (AI berlabel) dan Teman Asli berbasis lokasi: radius 5/10/25/50 km atau **Semua Lokasi** (seluruh Indonesia/dunia, default), urut terdekat/nama/minat (v1.0.1).
Terhubung ChainlySSO (1 login semua aplikasi) dan Chainly Super App.

- Live: https://zmsg.my.id/chainlychat/
- Super App: https://zmsg.my.id/chainlysuperapp/
- ID|EN, mode gelap/terang, PWA (install + offline shell), mobile-first.

## Kejujuran demo

- Kontak bot dan **Teman Virtual adalah AI berlabel**, bukan orang asli.
  Mereka membalas kontekstual sesuai minat, ingat konteks lokal, bisa kirim
  stiker dan mengajak main game / nonton ChainlyVideo.
- **Teman Asli Sekitar memakai Firebase** (project `match-friends-516902`):
  Anonymous Auth + Firestore `chainlychat_profiles`, `chainlychat_chats`,
  `chainlychat_chats/{id}/messages`, `chainlychat_blocks`, `chainlychat_reports`.
  Profil opt-in hanya nama panggilan + kota kasar + minat; koordinat disimpan
  dibulatkan 2 desimal (~1 km), lokasi persis tidak pernah ditampilkan,
  jarak dihitung di client dan dibulatkan. Bisa sembunyi, hapus profil,
  blokir, dan lapor.
- Saldo = `chainlybank_state` (sumber tunggal ChainlyBank), poin =
  `chainly_points`, konfirmasi PIN ChainlyBank. Semua fiktif demo di browser.
- Panggilan suara/video ke bot adalah simulasi UI (pratinjau kamera sendiri
  bila izin diberikan). Panggilan asli antar HP menyusul via WebRTC/PeerJS
  dengan Firestore sebagai signaling.

## Aktivasi Teman Asli (pemilik Firebase project)

1. Firebase Console → project `match-friends-516902` → Authentication →
   Sign-in method → **Anonymous → Enable**.
2. Firestore Database → Rules → paste isi `firestore.rules` → **Publish**
   (atau `firebase deploy --only firestore:rules`).
3. Buka https://zmsg.my.id/chainlychat/ → Cari Teman → Teman Asli Sekitar →
   Buat Profil & Tampil. Pengguna lain yang membuka link yang sama akan
   muncul terurut jarak terdekat dan bisa chat realtime antar HP.

Sebelum dua langkah itu, aplikasi menampilkan status jujur
"Firebase belum diaktifkan" dan tidak mengarang daftar pengguna.

## v1.3.0
- Permintaan Chat: orang asing bisa chat duluan dari Cari Teman Asli, masuk history tab Permintaan dengan notifikasi Terima/Tolak/Blokir. Maks 3 pesan sebelum diterima, penerima tidak bisa balas sebelum menerima, ditolak tidak bisa kirim lagi. Field Firestore `status` (requested/accepted/rejected) + `requestedBy`; rules yang sudah terbit mengizinkan peserta update status, tidak perlu ubah rules.

## v1.2.0
- Belum login ChainlySSO: buka ChainlyChat langsung diarahkan ke halaman login ChainlySSO (`/chainlyid/?authorize=chainlychat&redirect=/chainlychat/`), setelah login kembali otomatis. Logout kembali ke SSO. Anti redirect-loop bila login dibatalkan.

## v1.1.0
Chat realtime Teman Asli (onSnapshot, typing, presence, read receipts, unread live). Daftar Chat hanya chat asli; chat bot disembunyikan default, toggle "Tampilkan chat bot" di Pengaturan.
