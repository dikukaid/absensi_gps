Product Requirements Document (PRD)
Sistem Absensi & Payroll Modular (v1.2)
Tech Stack: Google Spreadsheet (Database) • Google Apps Script (Backend API) • GitHub Pages (FrontEnd PWA)

1. Ringkasan Proyek
Sistem absensi dan penggajian berbasis web yang mobile-friendly dan hemat biaya. Pegawai melakukan absensi melalui HP dengan validasi Jadwal Shift, Radius Lokasi GPS, dan Foto Selfie, sementara Admin/Owner mengelola operasional, jadwal rotasi, serta tracking payroll dari satu dashboard terpusat.

2. Arsitektur & Struktur Modul Backend (Google Apps Script)
File Modul	Status	Fungsi Utama
00_SetupDB.gs	✅ Selesai	Menu kustom 1-klik di Google Sheets untuk membuat & memformat 7 sheet database secara otomatis beserta dropdown validasi.
01_MainAPI.gs	✅ Selesai	Endpoint doGet/doPost, autentikasi Login & Ganti Password (SHA-256), validasi Jadwal & Radius GPS (Haversine), upload foto selfie ke Google Drive, getCompanyProfile, dan logging aktivitas.
02_Telegram.gs	✅ Selesai	Pengiriman notifikasi real-time ke Telegram (Masuk, Pulang, Mulai/Selesai Lembur, Perubahan Jadwal, Payroll Lunas) + opsional kirim foto.
03_Jadwal.gs	✅ Selesai	Auto-generate jadwal rotasi (misal: 3 hari masuk, 1 hari libur, lalu ganti shift) & edit jadwal khusus Admin/Owner.
04_Payroll.gs	✅ Selesai	Perhitungan & generate rekap gaji (HARIAN, MINGGUAN, BULANAN), tracking pembayaran (BELUM_BAYAR/LUNAS), metode (TRANSFER/TUNAI), serta filter laporan bulanan.
Konfigurasi Wajib appsscript.json (oauthScopes)
Agar UrlFetchApp.fetch (Telegram/Wablas) dan penyimpanan Drive berjalan tanpa error izin:
{
  "timeZone": "Asia/Jakarta",
  "dependencies": {},
  "exceptionLogging": "STACKDRIVER",
  "runtimeVersion": "V8",
  "oauthScopes": [
    "https://www.googleapis.com/auth/spreadsheets.currentonly",
    "https://www.googleapis.com/auth/script.external_request",
    "https://www.googleapis.com/auth/drive"
  ]
}

3. Struktur Database (Google Spreadsheet)
Settings — KEY, VALUE, KETERANGAN
Konfigurasi sistem: APP_NAME, DEFAULT_PASSWORD, DRIVE_FOLDER_ID, TELEGRAM_BOT_TOKEN, TELEGRAM_CHAT_ID, WABLAS_DOMAIN, WABLAS_TOKEN, TIMEZONE.
Identitas Tempat Kerja:
COMPANY_NAME: Nama usaha/tempat kerja (tampil di Header App, Slip Gaji, Telegram & WA).
COMPANY_ADDRESS: Alamat lengkap untuk header Slip Gaji.
COMPANY_PHONE: Nomor telepon/WA resmi tempat kerja.
COMPANY_LOGO_URL: Link URL logo publik.
Profil_Absen — ID_PROFIL, NAMA_DIVISI, JAM_MASUK, JAM_PULANG, LATITUDE, LONGITUDE, RADIUS_METER, TOLERANSI_TELAT_MENIT, STATUS
Pegawai — ID_PEGAWAI, NIK_KTP, NAMA_LENGKAP, NO_HP_USERNAME, PASSWORD_HASH, WAJIB_GANTI_PW, ROLE, ID_PROFIL_DEFAULT, SKEMA_PAYROLL, GAJI_POKOK_OR_HARIAN, TARIF_LEMBUR_PER_JAM, URL_FOTO_KTP, STATUS_AKTIF, TGL_DAFTAR
Jadwal — ID_JADWAL, TANGGAL, ID_PEGAWAI, NAMA_PEGAWAI, ID_PROFIL, STATUS_JADWAL, DIUBAH_OLEH, CATATAN
Absensi — ID_ABSEN, TIMESTAMP, TANGGAL, JAM, ID_PEGAWAI, NAMA_PEGAWAI, ID_PROFIL, JENIS_ABSEN, LATITUDE, LONGITUDE, JARAK_METER, URL_FOTO_SELFIE, STATUS_VALIDASI, TELAT_MENIT, ESTIMASI_UPAH, CATATAN
Payroll_Tracking — ID_PAYROLL, PERIODE_LABEL, TGL_MULAI, TGL_SELESAI, ID_PEGAWAI, NAMA_PEGAWAI, SKEMA_PAYROLL, TOTAL_HADIR, TOTAL_JAM_LEMBUR, TOTAL_GAJI, METODE_BAYAR, STATUS_BAYAR, TGL_BAYAR, CATATAN
Log_Aktivitas — TIMESTAMP, USER, AKSI, DETAIL
Standar Format Data Lokal
Tanggal: dd-mm-yyyy
Jam: 24 jam (HH:mm)
Nominal Rupiah: pemisah ribuan titik (#,##0)
Nomor HP & NIK KTP: format Teks (@) agar angka 0 di depan tidak hilang.
Standar Ukuran Logo Tempat Kerja
Logo Persegi (1:1): 300 × 300 px, PNG transparan, < 200 KB.
Logo Memanjang (3:1): 600 × 200 px, PNG transparan, < 200 KB.
Format URL Google Drive: https://lh3.googleusercontent.com/d/FILE_ID_ANDA (akses Anyone with the link can view).

4. Fitur Utama (Fase 1 - MVP)
Profil Absen (Divisi & Lokasi): Menentukan jam masuk/pulang, koordinat GPS, radius maksimal (meter), dan toleransi keterlambatan.
Database Pegawai: Input manual atau OCR KTP. Nomor HP menjadi username, password dibuat otomatis (DEFAULT_PASSWORD), dan wajib diganti saat login pertama (disimpan sebagai SHA-256 hash).
2 Halaman Terpisah (GitHub Pages):
index.html: Halaman Login & Absen Pegawai (Kamera Selfie + GPS real-time + info gaji/jadwal).
admin.html: Dashboard Admin/Owner (Dark Sidebar) untuk kelola Profil, Pegawai, Jadwal Rotasi, dan Tracking Payroll.
Penjadwalan Otomatis & Validasi Ketat:
Auto-generate rotasi (contoh: 3 hari masuk, 1 hari libur, ganti shift otomatis).
Absen di luar jadwal otomatis ditolak (DITOLAK_JADWAL).
Perubahan/tukar shift hanya dapat dilakukan oleh Admin/Owner.
Notifikasi Telegram Real-Time: Laporan otomatis setiap ada absen Masuk, Pulang, Mulai Lembur, Selesai Lembur, Perubahan Jadwal, dan Payroll Lunas.
Multi-Skema Payroll & Tracking Pembayaran:
Mendukung HARIAN, MINGGUAN, dan BULANAN.
Tabel tracking status BELUM_BAYAR / LUNAS beserta metode TRANSFER / TUNAI.
Rekap bulanan otomatis menggabungkan seluruh periode mingguan/harian berdasarkan filter MM-yyyy.

5. Tahapan Pengembangan Berikutnya (Fase 2)
Slip Gaji Otomatis ke WhatsApp/Email: Mengirim slip gaji PDF/teks di jadwal tertentu dengan menyertakan COMPANY_NAME, COMPANY_ADDRESS, COMPANY_PHONE, dan COMPANY_LOGO_URL.
Reminder Absen via Wablas (WhatsApp): Notifikasi otomatis jika pegawai belum melakukan absen saat jam masuk sesuai profilnya (menampilkan COMPANY_NAME).
Menu Pengajuan Libur/Cuti: Pegawai mengajukan izin/cuti dari aplikasi → notifikasi masuk ke Telegram → dapat diverifikasi/disetujui melalui Sistem maupun Telegram.

6. Catatan Keamanan & Teknis
Password: Tidak disimpan dalam teks biasa setelah pegawai melakukan ganti password (menggunakan SHA-256).
CORS API: FrontEnd GitHub Pages mengirim request POST dengan Content-Type: text/plain;charset=utf-8 berisi string JSON agar bebas dari kendala CORS preflight di Google Apps Script.
Penyimpanan Foto: Foto selfie dikompres di sisi browser sebelum dikirim sebagai Base64 ke Google Drive agar cepat dan hemat kuota eksekusi GAS.
