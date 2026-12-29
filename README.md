# Catatan Keuangan (Veyra)

Aplikasi pencatat keuangan pribadi untuk Android yang **100% offline, tanpa akun, dan tanpa iklan**. Semua catatan pemasukan, pengeluaran, dompet, anggaran, tagihan, utang/piutang, foto/GIF kustom, widget layar utama, hingga hasil pindai struk disimpan dan diproses langsung di perangkatmu.

> Repositori ini adalah **saluran distribusi rilis resmi (APK), pembaruan otomatis, panduan pengguna, dan kebijakan privasi** untuk Catatan Keuangan.

[![Rilis Terbaru](https://img.shields.io/github/v/release/miftah12345678/catatan-keuangan?label=Rilis%20Terbaru&color=10B981)](https://github.com/miftah12345678/catatan-keuangan/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Android%207%2B-3DDC84)](#unduh-apk-resmi)
[![Privasi](https://img.shields.io/badge/Data-100%25%20Lokal%20di%20Perangkat-0F766E)](#privasi--keamanan)

---

## Unduh APK Resmi

Ambil berkas terbaru langsung dari halaman **[GitHub Releases](https://github.com/miftah12345678/catatan-keuangan/releases/latest)**.

Tersedia **2 edisi** agar kamu bisa memilih sesuai kebutuhan perangkat:

| Edisi | Nama Berkas | Cocok Untuk |
| :--- | :--- | :--- |
| **Edisi Lengkap (`full`)** | `catatan-keuangan-v2.9.0-full-arm64-v8a-release.apk` | Pengguna yang ingin fitur lengkap termasuk **Deteksi Notifikasi anti-promo (119 bank/e-wallet)** dan **Auto-Update in-app**. |
| **Edisi Ringan (`clean`)** | `catatan-keuangan-v2.9.0-clean-arm64-v8a-release.apk` | Pengguna yang tidak memakai baca notifikasi dan menginginkan APK tanpa izin sensitif agar lebih ramah pemindaian Google Play Protect. |

> **Pilih `arm64-v8a`** untuk hampir semua HP Android modern (2018 ke atas). Gunakan varian **`armeabi-v7a`** hanya untuk HP Android 32-bit lama.

---

## Fitur Utama

- **Dompet & Kartu Fisik + Foto/GIF Kustom:** Kelola Tunai, Bank, E-Wallet, Kartu Kredit (pelacakan limit & tanggal cetak tagihan), dan Kartu e-Money dalam tumpukan kartu fisik realistis berlogo resmi. Tersedia **9 tema kartu** (Otomatis, Metal, Titanium, Kaca, Karbon, Emas, Matte, Holografik, serta **Foto/GIF Kustom** dengan editor geser, zoom `1×–4×`, putar `90°`, dan potong), efek **tilt 3D pegas**, serta urutan kustom dompet dan kategori.
- **Catat Cepat, Kalkulator Keuangan & Patungan:** Input manual dilengkapi mini-kalkulator + **Kalkulator Keuangan & Mode Patungan (*Split Bill*)** khusus Rupiah (tombol `000`, diskon/PPN `%`, bagi tagihan dengan pajak & servis), **waktu transaksi opsional real-time** (`HH:mm` / `HH:mm:ss` + waktu relatif), tombol **`+ Lagi`**, **Quick Chat v2** (saran kategori & ikon otomatis, semantik `dari`/`ke`/`kepada`, `2x 15000`, `jam 14.30`), serta **Android App Shortcuts** (Catat, Pindai Struk, Pindai NFC, Rekap keuangan).
- **3 Widget Layar Utama Android (Offline, Tanpa Izin Baru):**
  - **Ringkasan Keuangan (`4×2`):** Total saldo, keluar/masuk hari ini, streak, dan 4 pintasan cepat (mengikuti mode sembunyikan saldo & sakelar nominal widget).
  - **Aksi Cepat Tanpa Saldo (`4×1`):** 5 tombol cepat (`Catat`, `Struk`, `NFC`, `Hitung`, `Rekap`) untuk privasi penuh tanpa menampilkan angka saldo.
  - **Kalkulator Rupiah (`4×3`):** Hitung langsung di layar utama HP lengkap tombol `000` dan tombol **`Catat →`** menuju form transaksi.
- **Rekap Keuangan 5-Rentang, Grafik Donut, Insight & Ekspor:** Analisis arus kas **Hari ini, Minggu, Bulan (siklus gajian), Tahun, hingga Semua** lengkap dengan **Kartu Insight 100% offline**, Grafik Donut interaktif yang terhubung ke filter **Riwayat** (*Live Summary*, **Pencarian Nominal Pintar** `25rb`/`25k`/`25.000`, urut nominal), tren arus kas, 3 pengeluaran terbesar, serta **Ekspor CSV periode / Bagikan ringkasan teks**.
- **Pindai Struk & Bagikan Screenshot Transfer (Offline):** Foto struk belanja atau tekan **Bagikan (Share)** dari screenshot bukti transfer BCA, Livin', DANA, GoPay, atau QRIS langsung ke Catatan Keuangan — teks dibaca lokal di HP dengan praproses kontras struk thermal, validasi total, tombol **Simpan langsung 1 ketukan**, dan editor teks OCR untuk proses ulang.
- **Pindai Kartu NFC Universal Indonesia:** Cek & sinkronkan saldo + riwayat **KAI Commuter KMT (FeliCa), Mandiri e-Money, BCA Flazz, BNI TapCash, BRI BRIZZI, JakCard/JakLingko, MRT/FeliCa Transit**, serta deteksi **EMV Contactless (Visa/Mastercard/GPN/JCB)** & ikat **UID** kartu NFC dengan pengaman anti-dobel.
- **Deteksi Notifikasi Anti-Promo 119 Bank & E-Wallet *(Edisi Lengkap)*:** Memisahkan aplikasi yang terpasang di HP-mu, menyaring iklan/promo/OTP secara ketat di RAM, mendukung format notifikasi Indonesia & Inggris, dilengkapi status 3-lapis + diagnostik, dan mengubah transaksi nyata menjadi draf yang tetap menunggu persetujuanmu sebelum tersimpan.
- **Anggaran, Pos Target, Tagihan & Utang/Piutang:** Batas anggaran per kategori dengan siklus tanggal gajian & **Jatah Aman Harian (`Rp X/hari`)**, kalender tagihan rutin + pengingat lokal, pos target tabungan, serta pencatatan utang/piutang dengan dukungan cicilan.
- **Tema Personal, Streak Harian Lv1–Lv12 & Kartu Pamer:** Pilih **8 warna aksen** & **7 latar aplikasi** (termasuk **Fluted Glass** & **Foto/GIF Kustom** dengan editor potong + slider Gelapkan/Blur). Jaga kebiasaan mencatat lewat *Hari Tanpa Pengeluaran* & 3 nyawa pelindung per bulan, hitung mundur tengah malam real-time, **Jalur Streak Lv1–Lv12** (hingga 1.095 hari *Legenda*), serta bagikan **5 kartu pamer** (Struk, Editorial, Monolith, Kalender, **Api**) tanpa angka saldo.
- **Kunci Privasi & Cadangan Lokal:** Kunci aplikasi menyeluruh dengan Biometrik (sidik jari/wajah) atau PIN 6 digit dengan **jeda kunci otomatis 5 menit** (bisa diatur), opsi pelindung layar *Recent Apps* (default mati), serta ekspor/pulihkan cadangan JSON & CSV kapan saja.

---

## Cara Pemasangan & Panduan Singkat

### 1. Memasang atau Memperbarui APK
1. Unduh berkas APK dari [Releases terbaru](https://github.com/miftah12345678/catatan-keuangan/releases/latest).
2. Buka berkas APK di pengelola berkas Android, izinkan *Pasang aplikasi tidak dikenal* untuk browser/file manager jika diminta, lalu ketuk **Pasang**.
3. Jika memperbarui dari **v2.8.0 ke v2.9.0**, cukup pasang APK baru menimpa versi lama — **jangan hapus aplikasi lama** agar seluruh data lokalmu tetap aman.
   - *Catatan migrasi khusus dari v2.7.x (paket lama) ke v2.9.0 (`id.veyra.catatankeuangan`):* lakukan **Cadangkan data (JSON)** di versi lama terlebih dahulu, pasang `v2.9.0`, lalu pilih **Pulihkan cadangan JSON** dari layar sambutan atau menu Pengaturan.

### 2. Memasang Widget Layar Utama
1. Tekan dan tahan ruang kosong pada layar utama (Home Screen) HP Android-mu, lalu pilih **Widget**.
2. Cari **Catatan Keuangan**, lalu seret salah satu dari 3 widget yang tersedia: **Ringkasan Keuangan (4×2)**, **Aksi Cepat Tanpa Saldo (4×1)**, atau **Kalkulator Rupiah (4×3)**.
3. Untuk menyembunyikan angka saldo pada widget Ringkasan, buka **Pengaturan → Tampilkan nominal di widget** lalu matikan sakelarnya.

### 3. Mengaktifkan Akses Notifikasi Jika Dibatasi Android *(Edisi Lengkap)*
Pada Android 13, 14, 15, dan HyperOS/MIUI, sistem membatasi tombol **Izinkan akses notifikasi** untuk aplikasi yang dipasang di luar Play Store. Cara membukanya:

1. Tahan ikon **Catatan Keuangan** di layar beranda → pilih **Info apl**.
2. Gulir ke bawah (*Setelan lanjutan*) → nyalakan **Izinkan setelan yang dibatasi**.
   - *Catatan Samsung / Pixel / OPPO / Realme / Vivo:* ketuk ikon **titik tiga (`⋮`)** di pojok kanan atas halaman *Info apl* → pilih **Izinkan setelan yang dibatasi**.
3. Masih di halaman **Info apl**, masuk ke menu **Notifikasi** → nyalakan **Tampilkan notifikasi**.
4. Kembali ke aplikasi **Catatan Keuangan → Deteksi notifikasi → Pengaturan akses**.
5. Nyalakan **Izinkan akses notifikasi** hingga berwarna biru.

> Panduan bergambar & video lengkap (5 langkah) tersedia di [Panduan Mengaktifkan Akses Notifikasi](docs/panduan-akses-notifikasi/PANDUAN_AKSES_NOTIFIKASI.md).

---

## Privasi & Keamanan

- **Tanpa server & tanpa akun:** Seluruh database keuangan tersimpan lokal di penyimpanan internal perangkatmu.
- **Koneksi internet terbatas:** Aplikasi hanya memakai HTTPS saat memeriksa atau mengunduh pembaruan dari repositori GitHub resmi ini (tidak ada analitik, iklan, atau pelacakan pihak ketiga).
- **Verifikasi keaslian APK:** Setiap rilis menyertakan checksum **SHA-256** dan ditandatangani dengan sertifikat rilis permanen yang sama:
  - **Package ID:** `id.veyra.catatankeuangan`
  - **Signer DN:** `CN=Veyra Catatan Keuangan, OU=Mobile, O=Veyra, L=Jakarta, ST=DKI Jakarta, C=ID`
  - **Certificate SHA-256:** `5e6c3bad56d72a58a5e9a0327482380c314dcc9913d8ec84cc19320b9a601798`
- **Kebijakan Privasi:** Baca dokumen lengkap di [PRIVACY_POLICY.md](PRIVACY_POLICY.md).

---

## Dukung Pengembangan (Sukarela)

Catatan Keuangan dibuat **100% gratis, offline, tanpa iklan, dan tanpa fitur berbayar**. Jika aplikasi ini membantumu mengelola keuangan sehari-hari, kamu bisa mendukung pengembangan & pemeliharaan jangka panjang lewat:

### QRIS — Ham Store (`NMID: ID1024341229770`)
<p align="left">
  <img src="docs/donasi/qris_ham_store.jpg" alt="QRIS Ham Store — Dukung Catatan Keuangan" width="260" />
</p>

### E-Wallet & Transfer Bank *(a/n Ibham W)*

| Metode | Tujuan | Nomor | Atas Nama |
| :--- | :--- | :--- | :--- |
| E-Wallet | **DANA** | `082117696469` | Ibham W |
| E-Wallet | **OVO** | `082117696469` | Ibham W |
| E-Wallet | **GoPay** | `085781549773` | Ibham W |
| Bank | **Bank Jago** | `102354760774` | Ibham W |
| Bank | **SeaBank** | `901239129378` | Ibham W |
| Bank | **blu by BCA** | `007645431652` | Ibham W |

> Seluruh fitur aplikasi tetap 100% gratis tanpa syarat apa pun. Terima kasih banyak atas dukungannya!

---

## Lapor Bug, Masukan & Kontak

Menemukan kendala pada perangkat tertentu atau ingin memberi masukan? Kamu bisa menghubungi pengembang lewat:

- **WhatsApp:** [0821-1769-6469](https://wa.me/6282117696469)
- **Instagram:** [@ughbmm](https://instagram.com/ughbmm)
- **GitHub Issues:** [miftah12345678/catatan-keuangan/issues](https://github.com/miftah12345678/catatan-keuangan/issues)

Saat melapor kendala, mohon sertakan:
- Versi & edisi aplikasi (`Lengkap` atau `Ringan`)
- Merek HP & versi Android / HyperOS / One UI
- Langkah singkat untuk mereproduksi kendala *(tanpa menyertakan data saldo atau informasi pribadi)*
