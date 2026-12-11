# Apriori

Aplikasi web CodeIgniter 3 untuk toko online dengan analisis **algoritma Apriori**: mencari produk yang sering muncul bersama dalam transaksi, lalu menghasilkan aturan asosiasi dengan nilai support dan confidence.

## Fitur

- **Analisis Apriori**: upload data transaksi dari Excel, pilih rentang tanggal, atur minimum support dan confidence, lalu lihat itemset (1, 2, dan 3 item) dan aturan asosiasinya
- **Halaman toko**: katalog produk per kategori, artikel, dan keranjang belanja
- **Dashboard admin**: kelola produk, kategori, promosi, slider, artikel, transaksi, keluhan, user, dan laporan

## Teknologi

- PHP + CodeIgniter 3
- MySQL / MariaDB
- [PhpSpreadsheet](https://github.com/PHPOffice/PhpSpreadsheet) untuk membaca file Excel

## Instalasi

1. Clone repo ke folder web server (misalnya `htdocs` di XAMPP).
2. Pasang dependency:
   ```bash
   composer install
   ```
3. Buat database `db_apri_old`, lalu import `database/db_apri_old.sql`.
4. Sesuaikan koneksi database di `application/config/database.php`.
5. Buka aplikasi di browser. `base_url` terdeteksi otomatis dari host.

## Format data

Contoh file Excel untuk upload ada di folder `uploads/`, misalnya `CONTOH_DATA*.xls` dan `DATA_PENYEWAAN_3_TAHUN.xls`.

## Struktur penting

| Path | Isi |
|---|---|
| `application/controllers/Apriori.php` | Upload Excel dan proses mining Apriori |
| `application/controllers/Dashboard.php` | Panel admin |
| `application/controllers/Home.php` | Halaman toko |
| `application/views/back/` | Tampilan admin dan hasil Apriori |
| `application/views/front/` | Tampilan toko |
