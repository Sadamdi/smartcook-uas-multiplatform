# SmartCook — UAS Pemrograman Multiplatform

Repositori tugas UAS Pemrograman Multiplatform: aplikasi UTS yang dilanjutkan dengan fitur baru berbasis device capabilities (kamera dan galeri).

## Deskripsi Aplikasi

SmartCook adalah aplikasi Flutter (Android) untuk menemukan dan mengelola resep masakan. Aplikasi menyarankan resep dari bahan yang ada di kulkas, waktu makan, dan alergi pengguna, dilengkapi chatbot resep, daftar resep tersimpan, dan mode offline. Proyek ini adalah kelanjutan aplikasi UTS.

## Fitur Utama

- Beranda: rekomendasi resep per waktu makan (sarapan, makan siang, makan malam), kategori, dan pratinjau kulkas.
- Pencarian resep (dengan cache offline) dan chatbot resep dengan jawaban streaming.
- Resep tersimpan, profil, alergi, dan preferensi bahasa (Indonesia/Inggris).
- Kulkas: tambah, ubah, hapus bahan, peringatan kedaluwarsa, dan saran resep dari isi kulkas.
- Data resep, kulkas, dan favorit diambil dari REST API; hasil disimpan lokal supaya tetap tampil saat offline.

## Fitur Baru UAS: Foto Bahan (Kamera dan Galeri)

Pada halaman **Kulkas**, setiap bahan punya kotak foto. Mengetuknya membuka pilihan **Ambil foto** (kamera) atau **Pilih dari galeri**, atau **Hapus foto** bila sudah ada.

- Package: `image_picker` (kamera dan galeri) dan `path_provider` (folder dokumen aplikasi). Kode: `lib/service/photo_service.dart`, `lib/models/fridge_photo.dart`, `lib/controllers/fridge_controller.dart`, `lib/page/kulkas.dart`.
- Izin: `CAMERA` dan `uses-feature camera required=false` di `android/app/src/main/AndroidManifest.xml`. Galeri memakai Android Photo Picker sehingga tidak butuh izin penyimpanan.
- Penolakan izin ditangani: izin kamera ditolak menampilkan pesan yang mengarahkan ke pengaturan atau galeri; perangkat tanpa kamera, pembatalan, dan kegagalan lain juga punya pesan sendiri dan aplikasi tidak crash.
- Foto disalin ke `<folder dokumen>/fridge_photos/`, jalurnya disimpan di tabel SQLite `fridge_photos`, dan sumber terakhir (kamera/galeri) disimpan di SharedPreferences.

## Teknik Penyimpanan Data (dua teknik, sejak UTS)

- **SQLite** (`sqflite`, `lib/service/local_database.dart`): cache resep, daftar resep, isi kulkas, rencana masak, dan jalur foto bahan.
- **SharedPreferences**: pengaturan, bahasa, hari terakhir rencana masak, dan sumber foto terakhir.

## Pemrograman Asinkron

`Future`, `async`/`await`, dan `FutureBuilder`/`Obx` dipakai untuk permintaan API, akses SQLite, serta pengambilan dan penyalinan foto; indikator loading tampil selama foto diproses.

## Teknologi dan Package

Flutter, Dart, `get` (GetX), `http`, `dio`, `shared_preferences`, `sqflite`, `image_picker`, `path_provider`, `cached_network_image`, `flutter_markdown`, `firebase_auth`, `google_sign_in`.

## Cara Menjalankan

```bash
flutter pub get
flutter run
```

Aplikasi memerlukan API SmartCook yang aktif; alamat dasar API ada di `lib/config/api_config.dart`. Untuk menjalankan pengujian:

```bash
flutter test
```

Uji fitur foto: `flutter test test/photo_service_test.dart`.
