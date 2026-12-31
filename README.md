# NexHelp

NexHelp adalah aplikasi web untuk mempertemukan pemilik tugas dengan pekerja. Pemilik tugas memasang tugas. Pekerja mengajukan diri. Kedua pihak berkomunikasi di dalam aplikasi. Pembayaran dicatat di dompet. Poin tercatat di buku besar poin.

Aplikasi memakai Laravel 13, PHP 8.3, Tailwind CSS 4, dan Vite 8.

## Fitur

- Akun: daftar, masuk, keluar.
- Tugas: buat, ubah, lihat, ajukan, terima pengaju, selesaikan, verifikasi, batalkan.
- Obrolan per tugas: daftar pesan dan kirim pesan.
- Dompet: saldo dan riwayat transaksi.
- Poin: buku besar poin dan papan peringkat.
- Aktivitas pengguna.
- Laporan: kirim laporan terhadap pengguna atau tugas.
- Panel admin: pengguna, tugas, laporan, dan pembatasan akun.
- Pembatasan akun: middleware `CheckBanned` dan kolom `is_banned` serta `banned_until`.

## Peran

- Tamu: halaman sambutan, masuk, dan daftar.
- Pengguna masuk: semua fitur tugas, obrolan, dompet, poin, laporan.
- Admin: panel admin.

## Persyaratan

- PHP 8.3 atau lebih baru dengan ekstensi yang diminta Laravel.
- Composer 2.
- Node.js 20 atau lebih baru untuk membangun aset.
- Basis data. Berkas `.env.example` memakai SQLite. MySQL juga didukung.

## Cara Pasang

1. Pasang paket PHP.
   `composer install`
2. Pasang paket aset.
   `npm install`
3. Bangun aset.
   `npm run build`
4. Siapkan berkas lingkungan.
   `cp .env.example .env`
5. Buat kunci aplikasi.
   `php artisan key:generate`
6. Buat basis data SQLite bila memakai SQLite.
   `touch database/database.sqlite`
7. Jalankan migrasi.
   `php artisan migrate`

## Cara Menjalankan

- Jalankan peladen pembangunan.
  `php artisan serve`
- Buka `http://localhost:8000`.
- Untuk pengembangan aset, jalankan `npm run dev` di terminal lain.

## Struktur Folder

- `app/Http/Controllers`: pengendali halaman dan aksi.
- `app/Http/Middleware`: middleware `CheckBanned`.
- `app/Models`: model `Task`, `TaskApplication`, `Message`, `Transaction`, `PointLedger`, `Review`, `Report`, `User`.
- `database/migrations`: skema basis data.
- `resources/views`: tampilan Blade.
- `routes/web.php`: seluruh rute web.

## Pengujian

Perintah `php artisan test` tersedia dari PHPUnit 12. Direktori `tests/` belum ada di repositori ini, sehingga perintah tersebut belum menjalankan berkas uji.
