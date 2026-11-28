<div align="center">

<img src="Logo%20WestLib.jpg" alt="Westminster Library Archive Logo" width="180">

# Westminster Library Archive

### *Melestarikan Arsip, Mempermudah Akses*

**Sistem perpustakaan digital untuk pengelolaan koleksi, peminjaman, pengembalian, dan pencarian buku.**

[![Status](https://img.shields.io/badge/status-in%20development-7C3AED?style=for-the-badge)](#-status-proyek)
[![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)](https://laravel.com)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com)
[![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://mysql.com)

</div>

---

## Tentang Proyek

**Westminster Library Archive** adalah aplikasi perpustakaan berbasis web untuk mengelola koleksi buku, peminjaman, pengembalian, dan pencarian katalog digital. Sistem ini membantu petugas perpustakaan dan pengunjung menemukan informasi dengan cepat, teratur, dan mudah diakses.

> Dibangun sebagai proyek sekolah untuk mendukung pengelolaan perpustakaan melalui teknologi digital.

---

## Visi & Tujuan

<table>
<tr>
<td width="33%" valign="top">

### Akses Lebih Mudah

Memudahkan pengunjung menelusuri katalog dan memperoleh informasi koleksi buku secara digital.

</td>
<td width="33%" valign="top">

### Pengelolaan Terstruktur

Membantu petugas mengelola buku, anggota, peminjaman, dan pengembalian dalam satu sistem.

</td>
<td width="33%" valign="top">

### Arsip Lebih Terorganisasi

Menyediakan pencatatan data dan riwayat transaksi yang tertata untuk mendukung administrasi perpustakaan.

</td>
</tr>
</table>

---

## Fitur Utama

| Modul | Deskripsi |
|:--|:--|
| 🔎 **Pencarian & Penelusuran** | Menemukan koleksi buku berdasarkan katalog digital. |
| 📚 **Pengelolaan Koleksi** | Menambah, mengubah, dan mengatur data buku perpustakaan. |
| 👥 **Pengelolaan Anggota** | Mengelola data pengguna atau anggota perpustakaan. |
| 🔄 **Peminjaman & Pengembalian** | Mencatat proses peminjaman dan pengembalian buku. |
| 🕘 **Riwayat Transaksi** | Melihat rekam jejak peminjaman dan pengembalian. |
| 📊 **Dashboard Admin** | Menyajikan ringkasan data dan aktivitas perpustakaan. |

---

## Pengguna Sistem

- **Pengunjung / Anggota** — mencari koleksi dan melihat informasi buku.
- **Petugas Perpustakaan** — mengelola koleksi serta transaksi peminjaman dan pengembalian.
- **Pengurus Perpustakaan** — mengawasi administrasi dan pengelolaan sistem.
- **Administrator** — mengatur pengguna, data, dan pengoperasian dashboard.

---

## Teknologi

| Lapisan | Teknologi |
|:--|:--|
| Backend | Laravel & PHP |
| Frontend | Blade, Tailwind CSS |
| Database | MySQL |
| Build Tool | Vite |
| Kolaborasi | Git & GitHub |

---

## Alur Sistem

```mermaid
flowchart LR
    A[Pengguna] --> B[Pencarian Katalog]
    B --> C[Detail Buku]
    C --> D[Peminjaman]
    D --> E[Pencatatan Admin]
    E --> F[Riwayat Transaksi]
    F --> G[Pengembalian]
```

---

## Persyaratan Sistem

- PHP 8.2 atau lebih baru
- Composer
- Node.js dan npm
- MySQL
- Git

---

## Instalasi

### 1. Clone repository

```bash
git clone https://github.com/ynesss10/Westminster-Library-Archive.git
cd Westminster-Library-Archive
```

### 2. Install dependency

```bash
composer install
npm install
```

### 3. Konfigurasi environment

```bash
cp .env.example .env
php artisan key:generate
```

Buat database pada MySQL:

```sql
CREATE DATABASE westminster_library;
```

Sesuaikan konfigurasi dalam file `.env`:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=westminster_library
DB_USERNAME=root
DB_PASSWORD=
```

### 4. Migrasi dan seeding database

```bash
php artisan migrate
php artisan db:seed
```

### 5. Jalankan aplikasi

```bash
php artisan serve
```

Pada terminal lain:

```bash
npm run dev
```

Buka aplikasi melalui:

```text
http://127.0.0.1:8000
```

---

## Struktur Direktori

```text
Westminster-Library-Archive/
├── app/
│   ├── Http/
│   │   └── Controllers/
│   └── Models/
├── database/
│   ├── migrations/
│   ├── seeders/
│   └── factories/
├── resources/
│   ├── css/
│   ├── js/
│   └── views/
├── routes/
│   └── web.php
├── public/
├── tests/
├── .env.example
├── composer.json
└── package.json
```

---

## Tim Pengembang

| Nama | Peran |
|:--|:--|
| **Yones** | Project Leader |
| **Yones** | Backend Developer |
| **Davin & Dickson** | Frontend Developer |
| **Daniel** | UI/UX Designer |

---

## Status Proyek

> **Dalam Pengembangan** — tahun 2026

Proyek ini dikembangkan sebagai proyek sekolah atau akademik dalam tahap pengembangan fitur, pengujian, dan finalisasi.

| Informasi | Detail |
|:--|:--|
| Jenis Proyek | Sekolah / Akademik |
| Status | Dalam Pengembangan |
| Tahap | Pengembangan dan finalisasi |
| Tahun | 2026 |

> Informasi ini dapat diperbarui saat proyek selesai dikembangkan atau didokumentasikan dalam tahap final.

---

## Panduan Kontribusi

1. Buat branch baru berdasarkan fitur yang dikerjakan:

```bash
git checkout -b feature/nama-fitur
```

2. Lakukan perubahan dan gunakan pesan commit yang jelas:

```bash
git add .
git commit -m "feat: add catalog search"
git push origin feature/nama-fitur
```

3. Buka Pull Request dan jelaskan perubahan yang dilakukan.

Contoh prefix commit:

- `feat:` — penambahan fitur
- `fix:` — perbaikan
- `docs:` — perubahan dokumentasi
- `refactor:` — penyempurnaan kode

---

## Lisensi

Proyek ini menggunakan lisensi **MIT License**.

Lisensi memberikan izin untuk menggunakan, memodifikasi, dan mendistribusikan perangkat lunak sesuai ketentuan [MIT License](https://opensource.org/license/mit).

---

<div align="center">

### Westminster Library Archive

**Melestarikan Arsip, Mempermudah Akses**

</div>
