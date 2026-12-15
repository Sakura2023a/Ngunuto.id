PANDUAN INSTALASI & KONVERSI KE FILE .APK (ANDROID)
====================================================

1. CARA TERCEPAT (INSTAL LANGSUNG SEBAGAI APLIKASI ANDROID TANPA KOMPUTER):
   - Ekstrak file ZIP ini atau unggah isi folder ke GitHub Pages / Vercel.
   - Buka alamat webnya di Google Chrome Android.
   - Ketuk menu titik tiga (⋮) di pojok kanan atas -> pilih "Tambahkan ke layar utama" -> "Instal aplikasi".
   - Android akan otomatis membungkusnya menjadi paket WebAPK resmi yang muncul di laci aplikasi HP lengkap dengan ikon mandiri.

2. CARA MENGHASILKAN FILE MENTAH .APK (UNTUK DIBAGIKAN / DIINSTAL MANUAL):
   Karena lingkungan cloud tidak memiliki Android SDK compiler (Gradle/JDK), paket di dalam ZIP ini sudah disiapkan lengkap (index.html, manifest.json, sw.js, icon.svg) agar bisa langsung dikonversi menjadi .apk dalam 2 menit menggunakan salah satu cara berikut:
   - Opsi A (Online via PWABuilder - Gratis & Resmi dari Microsoft):
     1) Upload folder hasil ekstrak ZIP ini ke GitHub Pages / Vercel.
     2) Buka https://www.pwabuilder.com, tempel link web Anda, lalu klik "Package for Stores" -> pilih Android -> unduh file .apk siap instal.
   - Opsi B (Offline di Laptop Linux / Windows via Website 2 APK Builder atau Capacitor):
     1) Gunakan folder hasil ekstrak ZIP ini sebagai direktori sumber HTML lokal (www).
     2) Klik Build APK untuk langsung menghasilkan file ngunuta-studio.apk.
v1.0
