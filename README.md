# Kas Dinas (APK Android)

Aplikasi pencatat keuangan perjalanan dinas per proyek. Offline penuh, SmartScan nota (OCR di HP), banyak mata uang,
ekspor Excel (.xlsx) sesuai format laporan, CSV, dan versi cetak A4.

## Cara membuat APK lewat GitHub
1. Buat repositori baru di GitHub, lalu unggah SEMUA isi folder ini (termasuk folder `.github`).
2. Buka tab **Actions**. Build jalan otomatis, atau tekan **Build APK > Run workflow**.
3. Tunggu sekitar 5-8 menit sampai hijau. Buka run tersebut, bagian **Artifacts**, unduh **KasDinas-APK** (zip berisi `app-debug.apk`).
4. Ekstrak, kirim `app-debug.apk` ke HP, buka, izinkan "Pasang dari sumber tidak dikenal", lalu pasang.

Mengubah tampilan: edit `www/index.html`, commit, APK baru dibuat otomatis.
