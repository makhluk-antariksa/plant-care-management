# PlantCare — Aplikasi Manajemen Tanaman & Jadwal Perawatan

Aplikasi web berbasis **Laravel 12** untuk mengelola data koleksi tanaman, pengelompokan kategori tanaman, serta pencatatan jadwal/riwayat perawatan tanaman melalui antarmuka dashboard yang sederhana dan responsif.

## ✨ Fitur Utama
- **Dashboard** — Ringkasan informasi dan navigasi cepat ke seluruh modul manajemen tanaman.
- **Manajemen Kategori (CRUD)** — Tambah, lihat, edit, dan hapus kategori tanaman.
- **Manajemen Tanaman (CRUD)** — Pencatatan data tanaman yang terelasi dengan kategori masing-masing.
- **Manajemen Perawatan (CRUD)** — Pencatatan aktivitas dan jadwal perawatan untuk setiap tanaman.

## 🛠️ Tech Stack
- **Backend:** PHP `^8.2`, Laravel `^12.0`
- **Frontend:** Blade Template, Tailwind CSS (CDN)
- **Database:** SQLite (default Laravel) atau MySQL/MariaDB

## 📁 Struktur Utama Project
```text
├── app/Http/Controllers/
│   ├── DashboardController.php
│   ├── KategoriController.php
│   ├── TanamanController.php
│   └── PerawatanController.php
├── app/Models/
│   ├── Kategori.php
│   ├── Tanaman.php
│   └── Perawatan.php
├── database/migrations/   # Skema tabel kategori, tanaman, dan perawatan
├── resources/views/
│   ├── dashboard.blade.php
│   ├── kategori/
│   ├── tanaman/
│   ├── perawatan/
│   └── layouts/app.blade.php
└── routes/web.php
```

---

## 🚀 Cara Menjalankan Project Laravel (Panduan Lengkap Step-by-Step)

Kalau sudah lama tidak menjalankan project Laravel, ikuti langkah-langkah berikut dari awal sampai terbuka di browser.

### 1. Prasyarat
Pastikan di komputer sudah terinstall:
- **PHP >= 8.2** (bisa lewat Laragon, XAMPP, atau PHP standalone)
- **Composer** ([getcomposer.org](https://getcomposer.org/))
- **Git**

Cek cepat di terminal/CMD:
```bash
php -v
composer -V
```

### 2. Clone Repository
```bash
git clone https://github.com/makhluk-antariksa/plant-care-management.git
cd plant-care-management
```

### 3. Install Dependency PHP
```bash
composer install
```

### 4. Siapkan File `.env` dan App Key
- **Windows (CMD/PowerShell):**
  ```bash
  copy .env.example .env
  ```
- **macOS / Linux:**
  ```bash
  cp .env.example .env
  ```
Lalu generate application key:
```bash
php artisan key:generate
```

### 5. Siapkan Database
Pilih salah satu opsi berikut:

**Opsi A — SQLite (Paling Cepat, Tanpa Perlu Nyalakan MySQL)**
Di file `.env`, biarkan `DB_CONNECTION=sqlite` (sudah default). Buat file kosong `database/database.sqlite`:
```bash
# Windows PowerShell
New-Item database/database.sqlite -ItemType File -Force

# macOS / Linux
touch database/database.sqlite
```
Jalankan migrasi tabel:
```bash
php artisan migrate
```

**Opsi B — MySQL (Laragon / XAMPP)**
1. Nyalakan MySQL di Laragon/XAMPP.
2. Buat database baru bernama `plant_care` melalui phpMyAdmin atau MySQL CLI.
3. Ubah konfigurasi database di file `.env`:
   ```env
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=plant_care
   DB_USERNAME=root
   DB_PASSWORD=
   ```
4. Jalankan migrasi tabel:
   ```bash
   php artisan migrate
   ```

### 6. Jalankan Server Lokal
```bash
php artisan serve
```
*(Catatan: karena tampilan menggunakan Tailwind CSS via CDN, kamu tidak wajib menjalankan `npm install` atau `npm run build`.)*

### 7. Buka di Browser
Akses alamat berikut:
```text
http://127.0.0.1:8000/dashboard
```

---

## 💡 Troubleshooting Singkat
- **Error `No application encryption key has been specified`:** Jalankan `php artisan key:generate`.
- **Error koneksi database:** Pastikan file `.env` sudah sesuai (untuk SQLite pastikan `database/database.sqlite` ada; untuk MySQL pastikan service MySQL menyala dan nama DB sesuai).
- **Perubahan `.env` tidak terbaca:** Hentikan server (`Ctrl+C`), jalankan `php artisan config:clear`, lalu jalankan `php artisan serve` lagi.

## 👤 Author
**Zaki Salman** — GitHub: [@makhluk-antariksa](https://github.com/makhluk-antariksa)
