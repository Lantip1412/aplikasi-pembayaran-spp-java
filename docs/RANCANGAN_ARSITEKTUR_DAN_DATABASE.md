# Rancangan Arsitektur & Database — Aplikasi Pembayaran SPP (Java & MySQL)

Dokumen ini menjadi panduan struktur proyek, skema basis data MySQL, serta standar keamanan saat mengunggah dan mengembangkan kode sumber proyek Java NetBeans di repositori ini.

## 1. Struktur Paket Java yang Disarankan

```text
src/
├── config/
│   └── KoneksiDatabase.java     # Pengelola koneksi JDBC MySQL
├── model/
│   ├── Siswa.java               # Entitas data siswa
│   ├── Spp.java                 # Entitas tarif SPP per tahun
│   └── Pembayaran.java          # Entitas transaksi pembayaran
├── view/
│   ├── FormLogin.java           # Antarmuka login (JFrame)
│   ├── FormDashboard.java       # Menu utama admin/petugas
│   ├── FormSiswa.java           # CRUD data siswa
│   └── FormPembayaran.java      # Transaksi & riwayat SPP
└── Main.java                    # Entry point aplikasi
```

## 2. Usulan Skema Database MySQL (`db_spp_sekolah`)

```sql
CREATE DATABASE IF NOT EXISTS db_spp_sekolah
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;

USE db_spp_sekolah;

CREATE TABLE IF NOT EXISTS petugas (
  id_petugas INT AUTO_INCREMENT PRIMARY KEY,
  username VARCHAR(50) NOT NULL UNIQUE,
  password_hash VARCHAR(255) NOT NULL,
  nama_petugas VARCHAR(100) NOT NULL,
  level ENUM('admin', 'petugas') NOT NULL DEFAULT 'petugas'
);

CREATE TABLE IF NOT EXISTS spp (
  id_spp INT AUTO_INCREMENT PRIMARY KEY,
  tahun INT NOT NULL,
  nominal INT NOT NULL
);

CREATE TABLE IF NOT EXISTS siswa (
  nisn VARCHAR(20) PRIMARY KEY,
  nama VARCHAR(120) NOT NULL,
  kelas VARCHAR(30) NOT NULL,
  id_spp INT NOT NULL,
  FOREIGN KEY (id_spp) REFERENCES spp(id_spp)
);

CREATE TABLE IF NOT EXISTS pembayaran (
  id_pembayaran INT AUTO_INCREMENT PRIMARY KEY,
  id_petugas INT NOT NULL,
  nisn VARCHAR(20) NOT NULL,
  tgl_bayar DATE NOT NULL,
  bulan_dibayar VARCHAR(20) NOT NULL,
  tahun_dibayar VARCHAR(4) NOT NULL,
  id_spp INT NOT NULL,
  jumlah_bayar INT NOT NULL,
  FOREIGN KEY (id_petugas) REFERENCES petugas(id_petugas),
  FOREIGN KEY (nisn) REFERENCES siswa(nisn),
  FOREIGN KEY (id_spp) REFERENCES spp(id_spp)
);
```

## 3. Praktik Keamanan & Privasi Data

1. **Gunakan `PreparedStatement`:** Hindari penyusunan kueri SQL dengan penggabungan string (`+`) untuk mencegah SQL Injection.
2. **Simpan Password Ter-hash:** Gunakan algoritma hashing yang kuat (seperti BCrypt) untuk kolom `password_hash`.
3. **Data Uji Dummy:** Jangan pernah mengunggah data asli siswa (NISN, nama asli, alamat, atau nomor telepon) ke repositori publik; gunakan data sintetis/dummy untuk pengujian.
4. **Kredensial Eksternal:** Muat kredensial database dari file `.properties` lokal yang dikecualikan di `.gitignore` atau dari variabel lingkungan.
