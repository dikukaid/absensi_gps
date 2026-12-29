# Product Requirements Document (PRD)
## Sistem Absensi & Payroll — Sinar Kelabu Caffe
**Versi:** 2.0 (Update 29 Desember 2026)  
**Arsitektur:** Frontend GitHub Pages (HTML/JS/Tailwind) + Backend Google Apps Script (Web App API) + Database Google Sheets + Google Drive + Telegram Bot API

---

### 1. Identitas & Format Operasional
- **Nama Usaha / Brand:** Dinamis dari sheet `Settings` (`COMPANY_NAME`, `COMPANY_ADDRESS`, `COMPANY_PHONE`, `COMPANY_LOGO_URL`).
- **Format Tanggal & Waktu:** `dd-MM-yyyy`, 24 jam (`HH:mm`), zona waktu `Asia/Jakarta`.
- **Format Mata Uang:** Rupiah dengan pemisah ribuan titik (`Rp 150.000`).
- **Validasi Nomor HP:** Disimpan sebagai *Plain Text* (`@` / diawali `'`) agar angka `0` di depan tidak terhapus.

### 2. Struktur Modular Kode
| File | Fungsi Utama |
|---|---|
| `00_SetupDB.gs` | Inisialisasi otomatis 7 sheet (`Settings`, `Profil_Absen`, `Pegawai`, `Jadwal`, `Absensi`, `Payroll_Tracking`, `Log_Aktivitas`) + data dummy |
| `01_MainAPI.gs` | Routing `doGet`/`doPost`, autentikasi SHA-256, validasi GPS (Haversine), aturan 0.5 hari, otorisasi lembur, estimasi gaji berjalan, matriks kehadiran |
| `02_Telegram.gs` | Notifikasi Telegram real-time berisi **foto selfie** (`sendPhoto` blob), caption detail + link Google Maps, serta **pin lokasi** (`sendLocation`) |
| `03_Jadwal.gs` | Auto-generate jadwal rotasi & tukar shift oleh Admin |
| `04_Payroll.gs` | Hitung payroll bobot `1` / `0.5` hari, jam lembur, tracking bayar (`LUNAS`/`BELUM_BAYAR`), filter periode/nama/rentang tanggal |
| `05_MasterData.gs` | CRUD Profil Absen (koordinat, radius, toleransi) & Pegawai (upload KTP ke Drive) |
| `index.html` | Aplikasi pegawai: login, wajib ganti password awal, kamera selfie, GPS, kartu estimasi gaji bulan ini, kunci tombol lembur |
| `admin.html` | Dashboard Admin/Owner: ringkasan, master data, jadwal/rotasi, date picker, payroll (Cari, Tampilkan Modal, Print Laporan/Slip), matriks kehadiran |

### 3. Aturan Bisnis Utama
1. **Validasi Kehadiran & GPS:** Pegawai hanya dapat absen jika memiliki jadwal `MASUK`/`TUKAR_SHIFT` hari tersebut dan berada dalam radius `radius_meter` dari koordinat `Profil_Absen`.
2. **Potongan 0.5 Hari:**
   - Masuk melebihi `toleransi_telat` → `TELAT` → bobot hadir hari itu **`0.5` hari**.
   - Pulang lebih awal dari `jam_pulang` → `PULANG_CEPAT` → bobot hadir hari itu **`0.5` hari**.
3. **Otorisasi & Catatan Lembur:**
   - Tombol `MULAI_LEMBUR` dan `SELESAI_LEMBUR` **terkunci** kecuali jadwal pegawai hari tersebut diberi tag **`[LEMBUR_OK]`** oleh Admin.
   - Saat menekan `SELESAI_LEMBUR`, pegawai **wajib mengisi catatan** pekerjaan lembur.
4. **Laporan & Cetak Payroll:**
   - Tombol **Cari** memfilter payroll sesuai rentang Tanggal Mulai–Selesai.
   - Tombol **Tampilkan** membuka Modal ringkasan seluruh baris payroll & total nominal yang harus dibayar.
   - Filter **Mode (`Periode` / `Nama Pegawai`) + Bulan & Tahun + Print/Cetak** otomatis mencetak **Laporan Gaji Karyawan** (jika mode Periode) atau **Slip Gaji Perorangan** (jika mode Nama Pegawai), lengkap dengan `SUM` total gaji di bawah tabel.
   - **Matriks Kehadiran & Lembur** menampilkan kolom per hari: tanda `✓` (Full), `1/2` (Telat/Pulang Cepat), serta jam mulai–selesai lembur (`HH:mm-HH:mm`).

### 4. Roadmap Fase 2 (Berikutnya)
- Pengiriman otomatis Slip Gaji PDF/teks via WhatsApp (Wablas API) atau Email.
- Notifikasi pengingat Wablas untuk pegawai yang belum clock-in.
- Alur pengajuan & persetujuan Cuti/Izin melalui Bot Telegram.
