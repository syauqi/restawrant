# Restawrant

Restawrant adalah website restoran yang dibuat dengan Laravel 9. Pengunjung bisa melihat menu dan memesan meja, sedangkan admin mengelola semuanya lewat dashboard. Halaman publiknya berbahasa Indonesia.

![restawrant-preview](https://user-images.githubusercontent.com/46257169/184797401-19a87345-0027-4b51-a137-9e80d6177541.png)

## Status

Desember 2026: repo ini disimpan online sebagai referensi, tidak dikembangkan secara aktif, dan mungkin dikerjakan ulang nanti. Halaman demo tidak tersedia. Demo lama di Heroku sudah tidak ada.

## Fitur

Untuk pengunjung:

- Homepage yang menampilkan menu dan kategori
- Halaman per kategori dan halaman semua menu
- Reservasi meja dalam dua langkah: isi data diri, lalu pilih meja yang tersedia
- Waktu reservasi yang bisa dipilih: mulai dari sekarang sampai 7 hari ke depan, antara jam 17:00 dan 23:00. Jam aplikasi diatur ke UTC di `config/app.php`
- Meja yang ditawarkan hanya meja yang kursinya cukup dan belum direservasi di hari itu

Untuk admin, setelah login:

- Dashboard berisi daftar reservasi
- Tambah, edit dan hapus kategori, menu, meja dan reservasi
- Upload gambar untuk kategori dan menu, dan satu menu bisa masuk ke satu kategori atau lebih

Pendaftaran akun untuk umum dimatikan. Satu-satunya akun adalah akun admin yang kamu buat saat instalasi.

## Dibuat dengan

- Laravel 9.4.1 dan PHP 8.1
- Laravel Breeze 1.8.2 untuk login
- MySQL atau MariaDB
- Bootstrap 5.2.0-beta1, Splide 4.0.2 dan Swiper, dimuat dari CDN
- Template admin Cuba, ada di `public/cuba`

## Cara install dan menjalankan di local

Yang kamu butuhkan:

- **PHP 8.1.** PHP 8.0 terlalu lawas untuk kode ini, dan `composer.lock` tidak mengizinkan PHP 8.2 atau yang lebih baru. Cek versi PHP kamu dengan `php -v`.
- Composer 2
- MySQL atau MariaDB, misalnya dari XAMPP versi yang memakai PHP 8.1
- Koneksi internet, karena font, ikon dan beberapa script diambil dari CDN
- Node.js tidak diperlukan. File CSS dan JavaScript hasil build-nya sudah tersedia di `public`.

1. Download project ini dan install package PHP-nya. Di Command Prompt Windows, pakai `copy` sebagai pengganti `cp`.

   ```bash
   git clone https://github.com/syauqi/restawrant.git
   cd restawrant
   composer install
   cp .env.example .env
   php artisan key:generate
   php artisan storage:link
   ```

2. Nyalakan MySQL, lalu buat database kosong bernama `restawrant` lewat phpMyAdmin atau terminal:

   ```bash
   mysql -u root -e "CREATE DATABASE restawrant"
   ```

   Pengaturan bawaan di `.env` memakai user `root` dengan password kosong, sama seperti XAMPP. Kalau punyamu berbeda, ubah baris yang diawali `DB_` di `.env`.

3. Atur login admin kamu sendiri. Buka `database/seeders/Admin.php`, ubah nilai `email`, lalu ganti nilai `password` yang panjang itu dengan `bcrypt('your-own-password')`. Ganti `your-own-password` dengan password buatanmu sendiri. Jangan pakai password contohnya.

4. Buat tabel dan akun admin, lalu jalankan aplikasinya:

   ```bash
   php artisan migrate --seed
   php artisan serve
   ```

5. Buka `http://127.0.0.1:8000`. Pakai alamat ini persis seperti tertulis, karena tombol reservasi mengarah ke sana. Halaman login admin ada di `http://127.0.0.1:8000/login`.

### File database-nya di mana?

Tidak ada file `.sql`, dan kamu memang tidak membutuhkannya. Laravel membuat tabelnya dari file di `database/migrations` saat kamu menjalankan `php artisan migrate --seed`.

### Mengisi data awal

Setelah install, menu dan meja masih kosong, jadi reservasi belum bisa dipakai. Login sebagai admin, lalu isi data dengan urutan ini:

1. Kategori
2. Menu. Tulis harganya dalam ribuan: `25` akan tampil sebagai `Rp.25.000,00`.
3. Meja. Pilih status `Avalaiable` (di form memang tertulis begitu). Kalau tidak, pengunjung tidak akan melihat mejanya.

### Kalau ada masalah

- **404 Not Found:** jangan buka project ini lewat Apache, misalnya `localhost/restawrant`. Jalankan `php artisan serve` dan pakai alamat di langkah 5.
- **Gambar tidak muncul:** jalankan `php artisan storage:link`.
- **Ingin ganti password admin nanti:** jalankan `php artisan tinker`, lalu masukkan baris berikut. Ganti `your-new-password` dengan password barumu:

  ```php
  $admin = App\Models\User::where('is_admin', 1)->first();
  $admin->password = bcrypt('your-new-password');
  $admin->save();
  ```

## Keterbatasan

- **Belum aman untuk dipasang online apa adanya.** Laravel 9 sudah tidak mendapat perbaikan keamanan sejak Februari 2024, dan PHP 8.1 sejak Desember 2025. Aplikasi ini harus di-upgrade dulu.
- Ketersediaan meja tidak dicek lagi saat reservasi disimpan, jadi dua pengunjung bisa memesan meja yang sama.
- Membuka langkah kedua reservasi tanpa mengisi langkah pertama akan menghasilkan error, dan tidak ada email konfirmasi setelah reservasi dibuat.
- Tombol reservasi selalu mengarah ke `http://127.0.0.1:8000`. Kalau kamu memakai alamat lain, ubah di `resources/views/layouts/guest.blade.php`.
- Foto galeri, testimoni, logo perusahaan dan nomor telepon di homepage hanya contoh.
- `php artisan test` mengosongkan database yang diatur di `.env`, jadi pakai database terpisah untuk test. Test untuk pendaftaran akun sudah tidak sesuai dengan aplikasinya.
- Folder `docker` dan script `sail` tidak bisa langsung dipakai, karena file Docker Compose-nya tidak ada.

## Kredit

- Project ini berawal dari [tutorial reservasi restoran dengan Laravel 9](https://www.youtube.com/watch?v=8KaBeq9JzrQ) oleh [Laraveller](https://www.youtube.com/c/Laraveller), channel yang sekarang bernama Tony Xhepa
- Template admin Cuba oleh [Pixelstrap](https://www.pixelstrap.com/)
- [MangEs23](https://github.com/MangEs23), yang menjelaskan cara mengganti login admin di issue #1

Kalau project ini membantu kamu, kamu bisa mendukung saya di Trakteer:

<a href="https://trakteer.id/syaufy" target="_blank"><img src="https://cdn.trakteer.id/images/embed/trbtn-red-5.png" height="40" alt="Trakteer Saya"></a>

## Lisensi

[Lisensi MIT](LICENSE) berlaku untuk kode buatan saya sendiri, copyright © 2022 Syauqizaidan Khairan Khalaf. Template, gambar dan library bawaan tetap mengikuti lisensinya masing-masing.
