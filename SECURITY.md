# Keamanan

## Melaporkan masalah

Laporkan masalah keamanan secara privat ke pemilik repo.
Jangan buka issue publik untuk kredensial, token, atau data pengguna.
Jangan sertakan nilai rahasia dalam laporan, issue, pull request, atau log.

## Aturan berkas

Jangan commit berkas berikut:

- Berkas lingkungan, misalnya `.env` dan turunannya.
- Kunci aplikasi, kata sandi, dan token dalam bentuk apa pun.
- Berkas database lokal.
- Skrip debug atau skrip sekali pakai di root repo.

Gunakan `.env.example` hanya sebagai contoh nama variabel.
Nilai di `.env.example` harus kosong atau contoh yang tidak asli.
Simpan nilai asli hanya di pengelola lingkungan layanan hosting.

## Bila rahasia pernah ter-commit

Anggap rahasia itu sudah bocor, walaupun berkasnya sudah dihapus dari
tree saat ini. Penghapusan berkas tidak menghapus riwayat Git.

Pemilik wajib melakukan langkah berikut:

1. Ganti kunci aplikasi dengan kunci baru.
2. Ganti kata sandi database dan kredensial layanan lain yang terkait.
3. Cabut dan buat ulang token yang terkait.
4. Periksa log akses untuk pemakaian yang tidak dikenal.
5. Minta pengguna dan admin mengganti kata sandi bila database pernah bocor.
6. Pertimbangkan menulis ulang riwayat Git, lalu minta semua salinan lama
   dihapus. Langkah ini tidak menggantikan rotasi pada langkah 1 sampai 3.

Sesi lama dan data terenkripsi lama dapat tidak berlaku setelah kunci
aplikasi diganti. Rencanakan dampaknya sebelum rotasi di produksi.
