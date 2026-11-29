# Wolsefitness untuk Android (Capacitor)

Membungkus aplikasi Wolsefitness (folder `www/`) menjadi aplikasi Android asli. Fitur khusus HP: pengingat harian lewat notifikasi sistem (tetap muncul saat aplikasi ditutup), tombol Kembali Android, warna bilah status mengikuti tema, dan ekspor data lewat menu Bagikan.

## Yang perlu dipasang (sekali saja)
1. **Node.js 20 atau lebih baru**: https://nodejs.org
2. **Android Studio**: https://developer.android.com/studio (sudah termasuk Android SDK dan JDK). Buka sekali dan biarkan ia mengunduh komponen yang diminta.

## Langkah membuat aplikasi
Di folder ini buka terminal:
```
npm install
npm run setup
npm run open
```
- `npm install`: mengunduh Capacitor dan plugin.
- `npm run setup`: membuat proyek Android (`android/`), membuat ikon dan splash dari folder `assets/`, lalu menyalin `www/` ke proyek.
- `npm run open`: membuka proyek di Android Studio.

### Menghasilkan file APK
Di Android Studio: tunggu proses Gradle selesai, lalu menu **Build > Build Bundle(s) / APK(s) > Build APK(s)**. Hasil: `android/app/build/outputs/apk/debug/app-debug.apk`.
Atau lewat terminal: `cd android` lalu `./gradlew assembleDebug` (Windows: `gradlew.bat assembleDebug`).

### Memasang ke HP
- **Lewat kabel**: aktifkan Opsi Pengembang dan Debugging USB di HP, sambungkan, lalu tekan tombol Run (segitiga hijau) di Android Studio.
- **Kirim file APK**: salin `app-debug.apk` ke HP, buka, dan izinkan Pasang dari sumber tidak dikenal bila diminta.

## Mengubah isi aplikasi
Edit `www/index.html`, lalu jalankan `npm run sync` dan jalankan ulang dari Android Studio.

## Sebelum ke Play Store
- Ganti `appId` di `capacitor.config.json` (sekarang `com.wolse.fitness`) dengan milik Anda sendiri sebelum aplikasi pertama kali dirilis, karena tidak bisa diganti setelahnya.
- Buat build rilis bertanda tangan: Android Studio > Build > Generate Signed Bundle / APK > Android App Bundle (.aab).
- Akun Google Play Console: biaya sekitar $25 sekali bayar.

## Tentang aplikasinya
- **Data** tersimpan di HP itu saja. Cadangkan lewat Pengaturan > Ekspor data (dibagikan sebagai file JSON, misalnya ke Google Drive atau WhatsApp) dan pulihkan lewat Impor data. Menghapus data aplikasi atau mencopot pemasangan menghapus datanya.
- **Pengingat**: atur jam di Profil, lalu izinkan notifikasi saat diminta (Android 13 ke atas). Pengingat berulang setiap hari pada jam itu.
- **Asisten AI** berjalan di mode FAQ karena aplikasi tidak memakai layanan online.
- **iPhone**: proyek yang sama bisa dibuat untuk iOS (`npx cap add ios`), tetapi memerlukan Mac, Xcode, dan akun Apple Developer sekitar $99 per tahun.

## Jika ada masalah
- Konten tertutup bilah status atau tombol navigasi: beri tahu kami model HP dan versi Android-nya.
- `npm install` gagal karena versi paket: kirim pesan errornya.
