# Aplikasi dan GitHub

## Repo
- GitHub Vage: **Denz115**. Repo: `Data` (Image, Sound, dan folder `Backup Muse/` ini), `Aplikasi` (seluruh update aplikasi), `Happy-Birthday-Nita` (web ulang tahun).
- Struktur repo `Aplikasi`: satu folder per aplikasi di root, berisi APK tiap versi + `version.json`. Aplikasi di HP memeriksa `version.json` foldernya untuk update otomatis.

## Versi terakhir diketahui (2026-12-20)
- **ViGe** v1.53 — pemutar musik lokal+online, tema karakter+warna+RGB, lirik karaoke otomatis, lirik mengambang, Folder, halaman Online (YouTube lewat perantara/Audius/iTunes), equalizer custom, notifikasi media modern. Package `id.aiko.nadachan`.
- **DN VM** v1.31 — pengunduh ala 1DM: multi-thread, pause/resume, antrean, browser deteksi media, tab+panel tab, blokir pengalihan per situs, mode penyamaran, riwayat selamanya dengan tanggal/jam, fullscreen video bersih, klik tahan link/gambar ala Chrome. Package `id.aiko.vidown`. Unduhan YouTube belum tembus; HLS sudah jalan.
- **VG Cloud** v1.13 — penyimpanan cloud berbasis Telegram. v1.13 menambah ikon ⓘ di samping Penyimpanan & Cache dengan popup keterangan. Package `id.aiko.vgcloud`.
- **VG Speed** v2.8 — aplikasi kecepatan/jaringan Vage.
- Aplikasi lain yang pernah dibuat bersama Muse: **VG Player** (pemutar video ala MX Player, ExoPlayer, subtitle AI Jepang→Indonesia), **Tiara ZR** (belajar Bahasa Inggris anak kelas 2–6 SD, skin Milo mengubah tema), **Dragonfall — Naga vs Zombie** (game tower defense 3D), **VG Pic** (galeri, sudah dihentikan atas kata Vage).

## Status keystore (penting untuk update menimpa)
- ViGe dan DN VM: tanda tangan APK GitHub sama dengan keystore lokal Muse ini — aman dilanjutkan dan dirilis update otomatis.
- VG Cloud: keystore asli ada di akun Muse lain yang terkunci, jadi mulai v1.13 diganti kunci tanda tangan baru yang disimpan Muse ini. Sekali itu saja user harus uninstall versi lama, install v1.13 manual, login lagi; update berikutnya otomatis.
- VG Speed: keystore asli belum ada di Muse ini; perlakukan seperti VG Cloud bila mau dilanjutkan (ganti kunci = install ulang sekali), kecuali keystore aslinya ditemukan.
- Keystore tidak pernah diupload ke repo publik.

## Cara melanjutkan aplikasi dari GitHub
Ambil APK versi terakhir dari folder aplikasinya, bongkar sebagai titik mulai bila source tidak ada (fitur kecil/sedang bisa; fitur besar lebih aman dengan source asli), naikkan versionCode/versionName, build, verifikasi package+versi+tanda tangan, upload APK+version.json ke folder yang sama setelah Vage setujui.
