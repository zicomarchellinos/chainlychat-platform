# ChainlySocial

**v2.2.0 — username unik, cari nama/@username, Follow/Unfollow/Block, badge verified:**
Edit Profil bisa pasang @username unik (huruf kecil/angka/underscore 3-20,
klaim di `chainlychat_usernames`, ganti melepas yang lama; fallback simpan di
profil bila rules belum terbit). Cari Teman + Jelajahi: kotak cari besar,
ketik nama akun atau @username, hasil realtime kartu foto/nama/@username/badge
dengan Follow/Unfollow, Chat, Profil, menu ⋯ Blokir/Buka Blokir (konfirmasi;
blokir memutus follow dua arah, menyembunyikan postingan/status/chat, daftar
di Profil > Keamanan > Pengguna Diblokir, tersimpan `chainlychat_blocks`).
Deep link `?u=username` membuka profil. Badge verified biru ✓ di samping
nama/@username di profil, cari teman, feed, komentar, chat, live, channel,
komunitas, status — hanya bila liveness/Face ID selesai (`verifiedHuman`),
profil sendiri menampilkan Belum Verified + tombol Verify Liveness atau
Verified sejak tanggal; rules menolak badge palsu dari edit profil biasa
(true hanya bila dokumen akun sudah verifiedHuman).
Rules v2.2.0 di `firestore.rules` perlu diterbitkan parent di Console.

**v2.1.0 — rombak UI/UX gabungan Facebook + Instagram** (biru-putih Chainly):
Beranda ala FB (stories ring IG, composer "Apa yang kamu pikirkan?", feed
like/komentar/bagikan, Live Sekarang, saran teman, komunitas/channel),
Profil ala IG (foto besar, postingan/follower/mengikuti, grid foto, highlight,
Follow/Chat/Edit Profil), Jelajahi grid foto/video/live/orang, Reels vertikal,
notifikasi, nav bawah 5: Beranda, Jelajahi, Buat (+), Chat, Profil.
Semua fitur lama tetap ada di Buat + Menu Lainnya di Profil.

Chat, grup, saluran, status, panggilan, kirim saldo ChainlyBank & poin di chat,
Cari Teman Asli berbasis lokasi: radius 5/10/25/50 km atau **Semua Lokasi** (seluruh Indonesia/dunia, default), urut terdekat/nama/minat (v1.0.1).
Login mandiri ChainlyChat (email/password, Google, atau tamu) — tidak memakai SSO. Tile di Chainly Super App membuka ChainlyChat dengan loginnya sendiri.

- Live: https://zmsg.my.id/chainlysocial/ (link lama /chainlychat/ redirect ke sini)
- Super App: https://zmsg.my.id/chainlysuperapp/
- ID|EN, mode gelap/terang, PWA (install + offline shell), mobile-first.

## Kejujuran demo

- Kontak bot dan **Teman Virtual adalah AI berlabel**, bukan orang asli.
  Mereka membalas kontekstual sesuai minat, ingat konteks lokal, bisa kirim
  stiker dan mengajak main game / nonton ChainlyVideo.
- **Teman Asli Sekitar memakai Firebase** (project khusus `chainlychat` (Firestore `asia-southeast2` Jakarta)):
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

## Firebase project ChainlyChat

Sejak v1.4.0 Teman Asli memakai Firebase project khusus **ChainlyChat**
(`chainlychat`, Spark, Firestore `asia-southeast2` Jakarta, Anonymous +
Email/Password aktif, domain `zmsg.my.id` terotorisasi), terpisah dari
Match Friends. Cache chat/profil project lama dibersihkan otomatis di client.

## Aktivasi Teman Asli (pemilik Firebase project)

1. Firebase Console → project khusus `chainlychat` (Firestore `asia-southeast2` Jakarta) → Authentication →
   Sign-in method → **Anonymous → Enable**.
2. Firestore Database → Rules → paste isi `firestore.rules` → **Publish**
   (atau `firebase deploy --only firestore:rules`).
3. Buka https://zmsg.my.id/chainlychat/ → Cari Teman → Teman Asli Sekitar →
   Buat Profil & Tampil. Pengguna lain yang membuka link yang sama akan
   muncul terurut jarak terdekat dan bisa chat realtime antar HP.

Sebelum dua langkah itu, aplikasi menampilkan status jujur
"Firebase belum diaktifkan" dan tidak mengarang daftar pengguna.

## v1.4.1

- Fix match `permission-denied`: `openRealChat` langsung membuat chat bila pengecekan awal ditolak (chat belum ada di server), mengambil ulang bila sudah dibuat pihak lain.
- Riwayat versi di Profil diperbaiki (tidak lagi menampilkan kode mentah).

## v1.4.0
- Migrasi ke Firebase project khusus `chainlychat` (Jakarta), config baru,
  cache realChats/profil lama dibersihkan, uid anonim baru.

## v1.3.0
- Permintaan Chat: orang asing bisa chat duluan dari Cari Teman Asli, masuk history tab Permintaan dengan notifikasi Terima/Tolak/Blokir. Maks 3 pesan sebelum diterima, penerima tidak bisa balas sebelum menerima, ditolak tidak bisa kirim lagi. Field Firestore `status` (requested/accepted/rejected) + `requestedBy`; rules yang sudah terbit mengizinkan peserta update status, tidak perlu ubah rules.

## v1.2.0
- Belum login: halaman Login/Register ChainlyChat (`?auth=login` / `?auth=register`), email/password, Google, lupa password, atau tamu.

## v1.1.0
Chat realtime Teman Asli (onSnapshot, typing, presence, read receipts, unread live). Daftar Chat hanya chat asli; chat bot disembunyikan default, toggle "Tampilkan chat bot" di Pengaturan.

## v1.5.1 (27 Des 2026 malam)
- Rules `chainlychat_groups` diterbitkan di Console project `chainlychat`:
  grup asli (buat/pesan/polling/vote) aktif, anggota saja.
- VAPID Web Push certificate dibuat dan dipasang di client; token FCM
  tersimpan ke profil (`fcmToken`). Push saat aplikasi tertutup masih
  butuh pengirim server FCM (Cloud Functions/server), belum dipasang.
- Firebase Storage sekarang mewajibkan Blaze (berbayar) dan belum
  disetujui, jadi foto/voice asli memakai fallback gratis Firestore:
  foto dikompresi canvas maks 1280px JPEG ~0.7, voice maks 60 detik
  bitrate rendah, target data-URL <600 KB, disimpan sebagai
  `mediaType`/`mediaData`/`mediaDur` di dokumen pesan dengan
  `text` `[Foto]`/`[Voice]`. Penerima merender `<img>`/`<audio>`.

## v1.7.0 (27 Des 2026 malam)
- Login mandiri penuh: halaman Login/Register, Google (provider aktif, domain
  `zmsg.my.id`), email/password + konfirmasi + tampil/sembunyi password,
  lupa password, tamu. Pengguna tamu lama tetap lanjut, bisa tautkan email/Google
  tanpa kehilangan chat.
- Data akun di Firestore `chainlychat_users/{uid}` (owner-only): uid, nama,
  email, provider, createdAt, lastLoginAt, lastSeen, fcmToken, foto, status
  2FA, badge manusia. Profil publik `chainlychat_profiles` terpisah, tanpa email,
  hanya foto + badge Manusia Terverifikasi.
- Profil: ganti password (re-auth), 2FA TOTP authenticator + kode pemulihan
  sekali tampil (2FA tingkat aplikasi; MFA resmi Firebase butuh Identity
  Platform), foto profil kamera/upload persegi <200 KB, Verify Face ID
  (WebAuthn platform bila tersedia) + liveness kamera; wajah mentah tidak
  disimpan ke server.
- **Parent perlu publish `firestore.rules` terbaru** (chainlychat_users
  owner-only + field foto/2FA/badge) di Console project `chainlychat`.

## v1.8.0 (27 Des 2026 malam)
- ⭕ Status/Stories 24 jam foto/video/teks (`chainlychat_stories` + `viewers`),
  pemilik lihat penonton, balas via chat.
- 📣 Channel publik satu arah (`chainlychat_channels` + `posts`): pemilik
  posting, pengikut + reaksi ❤️👍🔥😮.
- 🏘️ Komunitas kota/kampus/hobi (`chainlychat_communities` + `events`):
  gabung/keluar, event ketemuan + RSVP.
- 💸 Kirim saldo/poin demo pakai PIN ChainlyBank (browser pengirim berkurang),
  penerima **klaim** (`chainlychat_transfers`) agar masuk ke ChainlyBank/poin
  browser-nya. Bukan uang sungguhan.
- ⏰ Chat terjadwal (`chainlychat_scheduled`) + pengingat: terkirim saat
  waktunya tiba selama aplikasi terbuka (belum ada server pengirim).
- 🎙️ Ruang Suara (`chainlychat_voice_rooms` + `signals`): WebRTC mesh maks
  6 orang, STUN publik tanpa TURN.
- 🎮 Game bareng (`chainlychat_games`): suit skor/ronde, tebak kata, catur
  aturan gerak dasar (tanpa rokade/en passant/skakmat otomatis), tersinkron.
- ▦ Profil publik + QR `?add=<uid>`, scan QR kamera (BarcodeDetector) atau
  tempel link.
- **Parent perlu publish `firestore.rules` v1.8.0** di Console project
  `chainlychat`; sebelum itu koleksi baru ditolak 403 (terbukti REST dua akun
  anonim 27 Des 2026 malam).

## v1.9.0 (27 Des 2026 malam)
- 🔴 Live streaming (`chainlychat_lives` + `viewers`/`comments`/`signals`):
  host kamera/mic atau audio-only, penonton gabung WebRTC mesh maks ~8
  (tanpa SFU/TURN), komentar realtime, reaksi hati, jumlah penonton,
  akhiri live, daftar Live Sekarang di ✨ Fitur.
- 📰 Sosial: Follow/Unfollow (`chainlychat_follows`), follower/following di
  profil sosial, feed postingan diikuti + semua (`chainlychat_posts` +
  `comments`), posting teks/foto terkompresi, like, komentar, bagikan ke
  chat, tombol Chat dari profil/postingan.
- **Parent perlu publish `firestore.rules` v1.9.0** (termasuk v1.8.0 bila
  belum) di Console project `chainlychat`.


## v2.0.0 Rebranding ChainlySocial (27 Des 2026 malam)
- Nama tampil di semua UI/login/register/profil/About/PWA: **ChainlySocial**
  (dulu ChainlyChat). URL utama `/chainlysocial/`, `/chainlychat/` redirect
  (query/hash diteruskan) agar link lama tetap jalan.
- Repo tetap slug `chainlychat-platform` dan Firebase project tetap
  `chainlychat` (internal), koleksi Firestore & kunci localStorage tidak
  berubah sehingga data akun/chat pengguna tetap utuh.
- Portfolio card, Ecosystem, dan tile Super App menjadi ChainlySocial.
