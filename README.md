# Laravel 13 CMS Starter Pack

Proyek ini adalah starter pack Laravel 13 untuk membangun sistem CMS (Content Management System) dengan fitur-fitur seperti WordPress, termasuk RBAC (Role-Based Access Control), Post, Categories, dan Taxonomies. Dapat digunakan sebagai alternatif WordPress untuk proyek-proyek custom seperti website ticketing, undangan pernikahan, top up game, atau aplikasi web lainnya yang memerlukan fitur CMS yang dapat dikustomisasi sesuai kebutuhan.

## Fitur Utama

- **RBAC**: Sistem kontrol akses berbasis peran untuk mengelola pengguna dan izin.
- **Post Management**: Buat, edit, dan kelola postingan seperti artikel atau konten dinamis.
- **Categories dan Taxonomies**: Organisasi konten dengan kategori dan taksonomi fleksibel, mirip WordPress.
- **Customizable**: Mudah dikustomisasi untuk berbagai jenis aplikasi web.

## Teknologi yang Digunakan

- **Laravel 13**: Framework PHP untuk backend.
- **Inertia.js**: Untuk integrasi seamless antara backend dan frontend.
- **React.js**: Untuk antarmuka pengguna yang interaktif.

## Instalasi

1. Clone repositori ini.
2. Jalankan `composer install` untuk menginstal dependensi PHP.
3. Jalankan `npm install` untuk menginstal dependensi JavaScript.
4. Konfigurasi file `.env` dengan pengaturan database dan lainnya.
5. Jalankan `php artisan migrate` untuk migrasi database.
6. Jalankan `php artisan db:seed` untuk sample data.
7. Jalankan `php artisan storage:link` untuk membuat symbolic link storage.
8. Jalankan `npm run dev` untuk development server frontend.
9. Jalankan `php artisan serve` untuk menjalankan aplikasi.

## Penggunaan

Sesuaikan fitur sesuai kebutuhan aplikasi Anda. Lihat dokumentasi Laravel dan Inertia.js untuk detail lebih lanjut.

### Demo Login

Untuk demo, gunakan kredensial berikut:

- **Email**: jamal.apriadi@gmail.com
- **Password**: Laravel13

## Kontribusi

Kontribusi terbuka. Silakan buat pull request atau issue untuk perbaikan dan fitur baru.

## Lisensi

Proyek ini menggunakan lisensi MIT.
