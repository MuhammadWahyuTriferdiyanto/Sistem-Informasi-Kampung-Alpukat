# Sistem Informasi Kampung Alpukat

Website sistem informasi untuk Kampung Alpukat, dibangun menggunakan Laravel dan JavaScript (Bootstrap 5). Sistem ini terdiri dari halaman publik yang dapat diakses oleh siapa saja, dan panel admin yang hanya dapat diakses oleh role admin untuk mengelola seluruh konten website.

## Fitur

**Halaman Publik**
- Beranda dengan statistik kampung, info penting, produk unggulan, artikel & galeri terbaru
- Profil kampung (sejarah, visi-misi, data statistik)
- Informasi (pengumuman, berita, kegiatan, regulasi) dengan fitur cari & filter
- Artikel seputar tips dan panduan budidaya alpukat
- Galeri foto kegiatan dan kebun
- Produk alpukat dengan tombol pesan langsung via WhatsApp
- Form kontak untuk mengirim pesan ke admin

**Panel Admin** (hanya untuk role admin)
- Dashboard ringkasan statistik dan aktivitas terbaru
- CRUD Informasi (pengumuman, berita, kegiatan, regulasi)
- CRUD Artikel dengan status draft/terbit
- CRUD Galeri foto
- CRUD Produk alpukat dan harga
- Pengaturan profil kampung
- Kelola pesan masuk dari pengunjung

## Tech Stack

- **Backend:** Laravel 10 (PHP 8.1+)
- **Frontend:** Blade Templates, Bootstrap 5, JavaScript
- **Database:** MySQL
- **Icon:** Font Awesome
- **Autentikasi:** Laravel Session Auth dengan middleware role admin

## Instalasi

1. Clone repository ini
   ```bash
   git clone https://github.com/username/sistem-informasi-kampung-alpukat.git
   cd sistem-informasi-kampung-alpukat
   ```

2. Install dependency
   ```bash
   composer install
   ```

3. Salin file environment
   ```bash
   cp .env.example .env
   ```

4. Generate application key
   ```bash
   php artisan key:generate
   ```

5. Buat database bernama `kampung_alpukat`, lalu sesuaikan kredensial di file `.env`
   ```env
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=kampung_alpukat
   DB_USERNAME=root
   DB_PASSWORD=
   ```

6. Jalankan migrasi dan seeder
   ```bash
   php artisan migrate --seed
   ```

7. Buat storage link untuk upload gambar
   ```bash
   php artisan storage:link
   ```

8. Jalankan server
   ```bash
   php artisan serve
   ```

9. Akses website
   - Website publik: `http://127.0.0.1:8000`
   - Login admin: `http://127.0.0.1:8000/admin/login`

## Akun Admin Default

```
Email    : admin@kampungalpukat.id
Password : admin123
```

Disarankan untuk mengganti password ini setelah login pertama kali.

## Struktur Project

```
app/
├── Http/Controllers/        → Controller halaman publik
├── Http/Controllers/Admin/  → Controller panel admin (CRUD)
├── Http/Middleware/IsAdmin.php  → Middleware pengecekan role admin
└── Models/                  → Model (Informasi, Artikel, Galeri, Produk, dll)

routes/web.php          → Routing seluruh website
database/migrations/    → Struktur tabel database
database/seeders/       → Data awal (akun admin & contoh data)
resources/views/
├── layouts/             → Layout utama (publik & admin)
├── pages/               → Halaman publik
└── admin/               → Halaman panel admin
```

## Lisensi

Project ini dibuat untuk keperluan sistem informasi desa/kampung dan bebas dimodifikasi sesuai kebutuhan.
