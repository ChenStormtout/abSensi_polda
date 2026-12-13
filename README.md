# Presensi Personel Offline

Aplikasi kiosk presensi pengenalan wajah **100% offline** berbasis **Flutter**, **Google ML Kit Face Detection**, dan **MobileFaceNet (TensorFlow Lite)** dengan penyimpanan lokal **SQLite** dan ekspor laporan **Excel (.xlsx)**.

---

## Fitur Utama

* **Deteksi & Pengenalan Wajah Offline:** Ekstraksi *face embedding* 192 dimensi (`112×112` RGB) menggunakan **MobileFaceNet TFLite** tanpa memerlukan koneksi internet.
* **Liveness & Quality Check:** Validasi kecerahan, ketajaman, sudut kepala, serta tantangan gestur (*kedip*, *senyum*, *toleh*) untuk mencegah pemalsuan foto/layar.
* **Mode Kiosk & Antrean Aman:** Layar penuh (*immersive*) dengan *wakelock*, mode siaga hemat daya, serta **wajib reset wajah antar-pengguna** (wajah harus menjauh sebelum pemindaian berikutnya aktif).
* **Proteksi Jam Perangkat:** Mendeteksi apabila waktu perangkat dimundurkan dari catatan presensi terakhir.
* **Panel Admin Terproteksi PIN:** Manajemen data personel (NRP, Nama, Jabatan, multi-sampel vektor wajah), pengaturan jam masuk/pulang, kalibrasi *threshold*, matriks rekapitulasi, dan ekspor langsung ke `.xlsx`.

---

## Panduan Singkat Operasional

* **PIN Admin Default:** `123456` (akses melalui ikon **Admin** di pojok kanan atas layar kiosk).
* **Aturan Absen Bergantian:** Setelah hasil absensi muncul, **mundur/jauhkan wajah dari kamera sebentar** hingga status kembali siap memindai sebelum personel berikutnya maju.
* **Pergantian Mode Otomatis:** Sistem otomatis memilih **MASUK** sebelum pukul `12:00` dan **PULANG** mulai pukul `12:00` (dapat diubah manual melalui tombol di bagian atas layar).

---

## Struktur Direktori (`lib/`)

```text
lib/
├── main.dart                      # Inisialisasi aplikasi, orientation lock, & wakelock
├── attendance_screens.dart        # Layar kiosk kamera, liveness prompt, & dialog PIN
├── admin_screens.dart             # Dashboard admin, manajemen personel, & pengaturan
├── enrollment_screen.dart         # Pendaftaran personel baru & pengambilan sampel wajah
├── app_settings.dart              # Penyimpanan konfigurasi & hash SHA-256 PIN admin
├── database_helper.dart           # Database SQLite lokal & cache vektor wajah di RAM
├── face_recognition_service.dart  # Pipeline ML Kit, quality filter, liveness, & TFLite
├── image_converter.dart           # Konversi stream YUV_420_888 / NV21 & crop wajah
├── face_matcher.dart              # Pencocokan vektor wajah & margin kandidat
├── face_math_utils.dart           # Normalisasi L2 & perhitungan Cosine Similarity
├── recap_matrix.dart              # Pengolahan matriks rekap kehadiran harian/bulanan
└── excel_exporter_service.dart    # Pembuatan & ekspor laporan presensi ke file .xlsx
