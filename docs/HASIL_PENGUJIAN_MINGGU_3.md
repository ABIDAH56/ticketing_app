# Hasil Pengujian Tugas Minggu 3

Tanggal uji: 29 Desember 2026. Browser: Chrome 159.0.8154.113, dikendalikan skrip.

Pengujian memakai salinan aplikasi dan database `ticketing_app_uji_minggu3` (salinan isi `ticketing_app`). Database utama hanya dibaca.

## Hasil per pemeriksaan

| No | Pemeriksaan | Sebelum perbaikan | Sesudah perbaikan |
|---|---|---|---|
| 1 | Login sebagai user | PASS | PASS |
| 2 | Halaman event menampilkan semua event | PASS | PASS |
| 3 | Detail event: judul, deskripsi, lokasi, gambar | PASS | PASS |
| 4 | Jenis, harga, stok tiket sesuai database | PASS | PASS |
| 4b | Checkout nonaktif saat jumlah 0 | PASS | PASS |
| 5a | Jumlah tidak bisa di bawah 0 | PASS | PASS |
| 5b | Jumlah dibatasi stok | PASS | PASS |
| 5 | Pilih 1 premium + 2 reguler: subtotal dan total benar | PASS | PASS |
| 6a | Modal konfirmasi menampilkan total benar | PASS | PASS |
| 6 | Pembelian selesai, diarahkan ke riwayat | PASS | PASS |
| 7 | Order dan detail order tersimpan | PASS | PASS |
| 8 | Stok berkurang sesuai jumlah | PASS | PASS |
| 9 | Riwayat hanya berisi semua order milik user | PASS | PASS |
| 10 | Detail order terbuka | PASS | PASS |
| 11 | Detail order sama dengan database | PASS | PASS |
| 12 | Jumlah melebihi stok ditolak, tidak ada yang tersimpan | PASS | PASS |
| 13 | Satu item gagal: seluruh transaksi batal | PASS | PASS |
| 14 | Input tidak valid ditolak (kosong, 0, negatif, tiket/event tidak ada) | PASS | PASS |
| 15 | Tidak ada error JavaScript untuk user login | PASS | PASS |
| 16 | Riwayat user lain kosong | PASS | PASS |
| 17 | User lain tidak dapat membuka order milik user pertama | FAIL | PASS |
| 18 | Tamu ke /orders diarahkan ke login | FAIL | PASS |
| 19 | Tamu ke detail order diarahkan ke login | FAIL | PASS |
| 20 | Tamu melihat detail event dan tombol Login untuk Checkout | PASS | PASS |
| 21 | POST order oleh tamu ditolak 401 | FAIL | PASS |
| 22 | Admin melihat riwayat dan detail transaksi baru | PASS | PASS |
| 23 | User biasa tidak dapat membuka riwayat admin | PASS | PASS |

Total: 23 dari 27 sebelum perbaikan, 27 dari 27 sesudahnya.

Tes bawaan (`php artisan test`): 23 lulus dan 2 gagal, sama sebelum dan sesudah perbaikan. `AuthenticationTest` mengharapkan `/dashboard` setelah login, sedangkan Modul 7 mengarahkan ke `/`. `ExampleTest` membuka beranda tanpa tabel, sedangkan beranda membaca database sejak Modul 12.

## Perbaikan akses order

Kode asli Modul 14 membiarkan tamu dan user lain membuka order milik orang lain (celah C7). Halaman "Pengelolaan Kualitas Proyek" di Notion mencatatnya sebagai DEF-01 dan DEF-02.

- `routes/web.php`: tiga route order masuk ke grup middleware `auth`.
- `OrderController::index()`: cadangan `User::first()` dihapus.
- `OrderController::show()`: order milik user lain dijawab 403.

## Celah lain yang tidak diubah

- C8: tamu mendapat error JavaScript di konsol pada detail event, tetapi halaman tetap berfungsi.
- C9: teks tombol menjadi "Konfirmasi (placeholder)" jika checkout gagal.
- C10: server tidak memeriksa apakah tiket milik event yang dikirim. Ini hanya bisa terjadi lewat request manual.
- Kotak "Cari Event" belum berfungsi (DEF-05), sama seperti di video Modul 12.
- Order tidak memiliki kolom status, dan waktu order memakai zona UTC.

## Screenshot

Ada di `docs/screenshots/minggu-3`: `01-detail-event.png`, `02-pemilihan-tiket.png`, `03-riwayat-pembelian.png`, `04-detail-order.png`.
