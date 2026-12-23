# Restawrant

Restawrant is a restaurant website built with Laravel 9. Visitors can browse the menu and book a table, and an admin manages everything from a dashboard. The public pages are in Indonesian.

![restawrant-preview](https://user-images.githubusercontent.com/46257169/184797401-19a87345-0027-4b51-a137-9e80d6177541.png)

## Status

December 2026: kept online as a reference, not actively developed, and may be reworked later. There is no live demo. The old Heroku demo is gone.

## What it does

For visitors:

- Homepage with menu items and categories
- Category pages and a full menu page
- Table booking in two steps: fill in your details, then choose a free table
- Bookings are accepted from now up to 7 days ahead, between 17:00 and 23:00. The app clock is set to UTC in `config/app.php`
- Only tables with enough seats that are not booked on that day are offered

For the admin, after login:

- Dashboard with a list of reservations
- Add, edit and delete categories, menus, tables and reservations
- Upload images for categories and menus, and put a menu in one or more categories

Public sign-up is turned off. The only account is the admin account that you create during setup.

## Built with

- Laravel 9.4.1 and PHP 8.1
- Laravel Breeze 1.8.2 for login
- MySQL or MariaDB
- Bootstrap 5.2.0-beta1, Splide 4.0.2 and Swiper, loaded from CDNs
- Cuba admin template, in `public/cuba`

## Run it locally

You need:

- **PHP 8.1.** PHP 8.0 is too old for this code, and `composer.lock` does not allow PHP 8.2 or newer. Check yours with `php -v`.
- Composer 2
- MySQL or MariaDB, for example from an XAMPP version with PHP 8.1
- An internet connection, because fonts, icons and some scripts come from CDNs
- Node.js is not needed. The compiled CSS and JavaScript are already in `public`.

1. Download the project and install the PHP packages. In the Windows Command Prompt, use `copy` instead of `cp`.

   ```bash
   git clone https://github.com/syauqi/restawrant.git
   cd restawrant
   composer install
   cp .env.example .env
   php artisan key:generate
   php artisan storage:link
   ```

2. Start MySQL and create an empty database called `restawrant`, in phpMyAdmin or in a terminal:

   ```bash
   mysql -u root -e "CREATE DATABASE restawrant"
   ```

   The default settings in `.env` are user `root` with an empty password, as in XAMPP. If yours is different, change the `DB_` lines in `.env`.

3. Set your own admin login. Open `database/seeders/Admin.php`, change the `email` value, and replace the long `password` value with `bcrypt('your-own-password')`. Do not keep the sample password.

4. Create the tables and the admin account, then start the app:

   ```bash
   php artisan migrate --seed
   php artisan serve
   ```

5. Open `http://127.0.0.1:8000`. Use this exact address, because the reservation button links to it. The admin login is at `http://127.0.0.1:8000/login`.

### Where is the database file?

There is no `.sql` file, and you do not need one. Laravel creates the tables from the files in `database/migrations` when you run `php artisan migrate --seed`.

### Add your first data

A new install has no menus or tables, so booking does not work yet. Log in as admin and add data in this order:

1. Categories
2. Menus. Type the price in thousands: `25` is shown as `Rp.25.000,00`.
3. Tables. Choose the status `Avalaiable` (it is spelled this way in the form), or visitors will not see the table.

### If something goes wrong

- **404 Not Found:** do not open the project through Apache, such as `localhost/restawrant`. Run `php artisan serve` and use the address in step 5.
- **Images do not show:** run `php artisan storage:link`.
- **Change the admin password later:** run `php artisan tinker` and enter these lines:

  ```php
  $admin = App\Models\User::where('is_admin', 1)->first();
  $admin->password = bcrypt('your-new-password');
  $admin->save();
  ```

## Known limits

- **Not safe to put online as it is.** Laravel 9 stopped getting security fixes in February 2024, and PHP 8.1 in December 2025. It needs an upgrade first.
- A free table is not checked again when the booking is saved, so two visitors can book the same table.
- Opening the second booking step without the first one gives an error, and no confirmation email is sent after a booking.
- The reservation button is fixed to `http://127.0.0.1:8000`. For another address, change it in `resources/views/layouts/guest.blade.php`.
- The gallery photos, reviews, company logos and phone numbers on the homepage are only sample content.
- `php artisan test` empties the database set in `.env`, so use a separate database for tests. The sign-up tests are out of date.
- The `docker` folder and `sail` script are not a working setup, because there is no Docker Compose file.

## Credits

- The project started from the [Laravel 9 restaurant reservation tutorial](https://www.youtube.com/watch?v=8KaBeq9JzrQ) by [Laraveller](https://www.youtube.com/c/Laraveller), a channel now called Tony Xhepa
- Cuba admin template by [Pixelstrap](https://www.pixelstrap.com/)
- [MangEs23](https://github.com/MangEs23), who explained how to change the admin login in issue #1

If this project helped you, you can support me on Trakteer:

<a href="https://trakteer.id/syaufy" target="_blank"><img src="https://cdn.trakteer.id/images/embed/trbtn-red-5.png" height="40" alt="Trakteer Saya"></a>

## License

The [MIT licence](LICENSE) covers the owner's own code, copyright © 2022 Syauqizaidan Khairan Khalaf. Bundled themes, images and libraries keep their own licences.

## Ringkasan (Bahasa Indonesia)

Restawrant adalah website restoran yang dibuat dengan Laravel 9. Pengunjung bisa melihat menu dan memesan meja. Admin mengelola kategori, menu, meja dan reservasi.

**Status (Desember 2026):** tetap online sebagai referensi, tidak dikembangkan secara aktif, dan mungkin dikerjakan ulang nanti. Demo sudah tidak ada. Jangan dipasang di internet apa adanya, karena versi Laravel dan PHP-nya sudah tidak mendapat perbaikan keamanan.

**Cara menjalankan (wajib PHP 8.1):**

1. Clone repo ini, masuk ke foldernya, lalu jalankan `composer install`.
2. Salin `.env.example` menjadi `.env`, lalu jalankan `php artisan key:generate` dan `php artisan storage:link`.
3. Buat database kosong bernama `restawrant` di phpMyAdmin.
4. Ganti email dan password admin di `database/seeders/Admin.php`. Isi password dengan `bcrypt('password-kamu')`.
5. Jalankan `php artisan migrate --seed`, lalu `php artisan serve`.
6. Buka `http://127.0.0.1:8000`. Login admin ada di `/login`.

**File database-nya di mana?** Tidak ada file `.sql`. Tabel dibuat otomatis oleh `php artisan migrate --seed`. Setelah itu, login sebagai admin dan isi kategori, menu dan meja dulu supaya reservasi bisa dipakai.
