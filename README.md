# DOMPETKU Android — v1.0.0

Proyek Android Studio untuk membungkus prototipe DOMPETKU menjadi aplikasi Android offline.

## Spesifikasi
- Kotlin + Android WebView
- Antarmuka lokal dari `app/src/main/assets/index.html`
- JavaScript DOM storage aktif agar data transaksi tersimpan lokal pada WebView
- Tidak meminta izin internet atau izin sensitif
- `allowBackup=false` untuk menghindari backup otomatis data aplikasi oleh Android

## Cara membuka dan membangun APK
1. Ekstrak ZIP ini.
2. Buka Android Studio.
3. Pilih **Open**, lalu pilih folder `DOMPETKU-Android`.
4. Tunggu Gradle Sync selesai. Jika diminta, pasang Android SDK Platform 35 dan Build Tools yang disarankan Android Studio.
5. Pilih **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
6. APK debug biasanya tersedia di `app/build/outputs/apk/debug/app-debug.apk`.

## Catatan penting
- File ini adalah source project Android, bukan APK yang sudah dikompilasi.
- Perlu Android Studio + Android SDK untuk menghasilkan APK.
- Data disimpan pada localStorage WebView di perangkat. Menghapus data aplikasi atau uninstall dapat menghapus transaksi. Gunakan fitur Cadangkan data secara berkala.
- Sebelum dipakai untuk data keuangan penting atau dipublikasikan, lakukan pengujian di perangkat nyata dan pertimbangkan migrasi ke database SQLite/Room dengan skema backup yang teruji.
