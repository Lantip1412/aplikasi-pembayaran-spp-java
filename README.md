# Aplikasi Pembayaran SPP Sekolah (Java NetBeans & MySQL)

Repositori proyek desktop untuk **sistem manajemen dan pencatatan pembayaran SPP sekolah** berbasis **Java (Swing / NetBeans IDE)** dan **MySQL**.

> **Status Repositori:** Tahap inisialisasi & dokumentasi kerangka proyek. Kode sumber proyek Java NetBeans dapat diunggah ke repositori ini mengikuti struktur dan panduan pada folder `docs/`.

## Tujuan & Lingkup Fitur yang Dirancang

- **Autentikasi Petugas / Admin:** Login petugas tata usaha untuk mengakses sistem administrasi SPP.
- **Manajemen Data Siswa & Kelas:** Pencatatan data siswa (NIS/NISN dummy untuk pengujian, nama, kelas, tahun ajaran).
- **Manajemen Tarif SPP:** Pengaturan nominal SPP per tingkat kelas atau tahun ajaran.
- **Transaksi Pembayaran SPP:** Pencatatan pembayaran bulanan, status lunas/belum lunas, serta cetak bukti pembayaran.
- **Laporan Pembayaran:** Rekap pembayaran per periode atau per kelas.

## Teknologi yang Direncanakan

- **Bahasa Pemrograman:** Java (JDK 8 / JDK 17+)
- **IDE & GUI Builder:** Apache NetBeans (Java Swing)
- **Database:** MySQL / MariaDB
- **Driver Database:** MySQL Connector/J (JDBC)

## Struktur Repositori

```text
.
├── .gitignore                                      # Pengecualian file build NetBeans, .class, .jar, & kredensial lokal
├── README.md                                       # Ringkasan proyek & panduan awal
└── docs/
    └── RANCANGAN_ARSITEKTUR_DAN_DATABASE.md        # Rancangan modul Java, skema SQL MySQL, & panduan konfigurasi JDBC
```

## Cara Memulai (Setelah Kode Sumber Diunggah)

1. Pasang **JDK** dan **Apache NetBeans IDE**.
2. Jalankan layanan **MySQL** (XAMPP/Laragon) dan buat database sesuai skema di [`docs/RANCANGAN_ARSITEKTUR_DAN_DATABASE.md`](docs/RANCANGAN_ARSITEKTUR_DAN_DATABASE.md).
3. Tambahkan pustaka **MySQL Connector/J** pada *Libraries* proyek di NetBeans.
4. Sesuaikan file konfigurasi koneksi database lokal (jangan commit kredensial produksi ke repositori publik).
5. Jalankan *Main Class* proyek dari NetBeans (`Run Project`).

## Dokumentasi Lengkap

Lihat [`docs/RANCANGAN_ARSITEKTUR_DAN_DATABASE.md`](docs/RANCANGAN_ARSITEKTUR_DAN_DATABASE.md) untuk usulan struktur paket Java, rancangan tabel SQL, dan praktik keamanan data siswa.
