# Catatan Keuangan (Veyra)

Aplikasi pencatat keuangan pribadi untuk Android yang **offline-first, gratis, tanpa akun pengembang, dan tanpa iklan**. Semua catatan pemasukan, pengeluaran, dompet multi-mata uang, portofolio aset/investasi, anggaran, tagihan, transaksi berulang, utang/piutang, foto/GIF kustom, widget layar utama, hingga hasil pindai struk disimpan dan diproses langsung di perangkatmu — dilengkapi **Cadangan Google Drive Pribadi (`drive.appdata` ala WhatsApp)** opsional dengan enkripsi AES-256-GCM (`.veyrabak`).

> Repositori ini adalah **saluran distribusi rilis resmi (APK), pembaruan otomatis, panduan pengguna, dan kebijakan privasi** untuk Catatan Keuangan.

[![Rilis Terbaru](https://img.shields.io/github/v/release/miftah12345678/catatan-keuangan?label=Rilis%20Terbaru&color=10B981)](https://github.com/miftah12345678/catatan-keuangan/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Android%207%2B-3DDC84)](#unduh-apk-resmi)
[![Privasi](https://img.shields.io/badge/Data-Offline--First%20%2B%20Drive%20Pribadi-0F766E)](#privasi--keamanan)

---

## Unduh APK Resmi (`v3.0.0`)

Ambil berkas terbaru langsung dari halaman **[GitHub Releases](https://github.com/miftah12345678/catatan-keuangan/releases/latest)**.

Tersedia **2 edisi** agar kamu bisa memilih sesuai kebutuhan perangkat:

| Edisi | Nama Berkas (`arm64-v8a`) | Ukuran | SHA-256 |
| :--- | :--- |---:| :--- |
| **Edisi Lengkap (`full`)** — Deteksi Notifikasi 119 app + Auto-Update in-app | `catatan-keuangan-v3.0.0-full-arm64-v8a-release.apk` | 38.5 MB | `ed46bfe68e55516669b61e638902e1c496565769f05534c9cdd971d69158e8b2` |
| **Edisi Ringan (`clean`)** — tanpa izin sensitif, ramah Google Play Protect | `catatan-keuangan-v3.0.0-clean-arm64-v8a-release.apk` | 38.5 MB | `bf9f29436cb99cbac8d5cb5e802b0f5a7c2201a1875a86cea3494726f243771e` |

> **Pilih `arm64-v8a`** untuk hampir semua HP Android modern (2018 ke atas). Varian 32-bit **`armeabi-v7a`** juga tersedia di halaman Releases (`full`: `18243d257aec6d5d9b0eac94b9c3dbbbb3f23ca9f3511d2425b087cc76ea0ad6`, `clean`: `e355547de8186861ca9f2e164a49a416288534ebf7ff0d5be3655c8cb8b54bb2`).

---

## Fitur Utama (`v3.0.0`)

- **Kekayaan Bersih (*Net Worth*), Aman Dipakai (*Safe-to-Spend*) & Pencarian Spotlight:** Beralih 1 ketuk antara **Total Saldo** dan **Kekayaan Bersih** tanpa penghitungan ganda kartu kredit, pantau sisa dana **Aman Dipakai** setelah tagihan & alokasi target, serta cari seluruh transaksi, dompet, tagihan, utang, aset, & aksi cepat dari satu **Spotlight Search**.
- **Cadangan Google Drive Pribadi (`drive.appdata` ala WhatsApp) & Enkripsi `.veyrabak`:** Cadangkan langsung ke folder privat aplikasi di Google Drive milikmu sendiri (0 server pengembang, 0 akses file lain) dengan **pemilih & ganti akun Google native** (0 izin baru), enkripsi **AES-256-GCM** (PBKDF2 100k), jadwal otomatis (**Harian / Mingguan / Bulanan**), kebijakan jaringan (**Hanya Wi-Fi / Data Seluler / Wi-Fi & Data**), **5 snapshot lokal otomatis**, & pemulihan 1-ketuk dari layar Onboarding.
- **Dompet Multi-Mata Uang (Valas), Portofolio Aset & Kartu Fisik 3D:** Kelola Tunai, Bank, E-Wallet, Kartu Kredit (siklus tagihan & 1-ketuk bayar), Kartu e-Money, dan dompet **Valas** (USD, SGD, EUR, JPY, MYR, SAR, dll.) dengan pembaruan kurs presisi 6 desimal (`base=USD`) + kunci kurs manual. Pantau **Portofolio Emas (harga real-time lewat tombol Sinkronkan), Deposito (pajak 20%), Reksadana, SBN, & Saham** di tab `Analisis → Aset & Target` lengkap dengan **Edit Aset** & **migrasi 1-ketuk Dompet lama → Aset** tanpa penghitungan ganda. Kartu mendukung **9 tema** termasuk **Foto/GIF Kustom** + editor potong interaktif & efek **tilt 3D pegas**.
- **Riwayat v3 (Kalender Heatmap, Aksi Massal & Skalabilitas 10.000+ Transaksi):** Beralih antara tampilan **Daftar** dan **Kalender Heatmap** bulanan, paginasi SQLite super cepat, **Pencarian Nominal Pintar**, serta tekan-lama **Aksi Massal** (ubah kategori, dompet, tag, atau hapus serentak).
- **Otomatisasi & Catat Super Cepat:** **Quick Chat v2 + Input Suara**, **Android Quick Settings Tile (*Catat Cepat*)**, **Aturan Pintar Lokal**, **Tag `#`**, **Pecah Transaksi (*Split*)**, **Penjaga Duplikat `<3` menit**, **Transaksi Berulang** (Gaji & Auto-Transfer), **Bayar Tagihan Variabel**, **Kalkulator Keuangan & Patungan (*Split Bill*)**, serta **3 Widget Layar Utama Android** (`Ringkasan 4×2`, `Aksi Cepat 4×1`, `Kalkulator Rupiah 4×3`).
- **Impor CSV Pintar & Laporan Keuangan PDF 100% Offline:** Impor catatan dari Excel/Sheets/app lain (auto-deteksi `,`/`;` & anti-duplikat) dan ekspor **Laporan PDF A4 offline** yang menghormati mode *Sembunyikan Nominal Saldo*.
- **Pindai Struk (Batch hingga 10 Struk) & Kartu NFC Universal Indonesia:** OCR on-device dengan praproses thermal + tombol simpan 1 ketuk + **Batch Share** hingga 10 gambar; pindai **KMT KAI (FeliCa), Mandiri e-Money, BCA Flazz, BNI TapCash, BRI BRIZZI, JakCard/JakLingko, MRT, & EMV Contactless** dengan anti-dobel 4 lapis.
- **Deteksi Notifikasi Anti-Promo 119 Bank & E-Wallet *(Edisi Lengkap)*:** Penyaringan ketat anti-promo/OTP di RAM, status 3-lapis + diagnostik, & **Silent-Death Guard** di Dynamic Island bila OS memutus layanan.
- **Tema Personal, Streak Lv1–Lv12 & Kunci Privasi:** **8 aksen** & **7 latar** (termasuk Fluted Glass & Foto/GIF tampil penuh di seluruh 4 tab), **Streak Lv1–Lv12** + 5 kartu pamer tanpa saldo, Kunci Biometrik/PIN dengan jeda 5 menit & **anti-brute-force PIN lockout**, plus **Pencarian Pengaturan & Kesehatan Data**.

---

## Cara Pemasangan & Panduan Singkat

### 1. Memasang atau Memperbarui APK
1. Unduh berkas APK dari [Releases terbaru](https://github.com/miftah12345678/catatan-keuangan/releases/latest).
2. Buka berkas APK di pengelola berkas Android, izinkan *Pasang aplikasi tidak dikenal* jika diminta, lalu ketuk **Pasang**.
3. Jika memperbarui dari **v2.8.0 / v2.9.0 ke v3.0.0**, cukup pasang APK baru menimpa versi lama — **jangan hapus aplikasi lama** agar seluruh data lokalmu tetap aman.
   - *Migrasi dari HP lama ke HP baru:* aktifkan **Cadangan Google Drive** di HP lama, lalu ketuk **Pulihkan dari Google Drive** di layar sambutan HP baru (atau gunakan berkas JSON / `.veyrabak`).

### 2. Memasang Widget & Quick Settings Tile
1. **Widget:** Tekan dan tahan layar utama HP → **Widget** → cari **Catatan Keuangan** (`Ringkasan 4×2`, `Aksi Cepat 4×1`, atau `Kalkulator Rupiah 4×3`).
2. **Quick Settings Tile:** Tarik panel kontrol cepat Android dari atas → ketuk **Edit** → seret ubin **Catat Cepat** ke panel aktif untuk membuka form transaksi dari layar mana pun.

### 3. Mengaktifkan Akses Notifikasi Jika Dibatasi Android *(Edisi Lengkap)*
Pada Android 13–15 dan HyperOS/MIUI, sistem membatasi tombol **Izinkan akses notifikasi** untuk aplikasi di luar Play Store:
1. Tahan ikon **Catatan Keuangan** → **Info apl** → gulir ke bawah → nyalakan **Izinkan setelan yang dibatasi** *(di Samsung/Pixel/OPPO/Vivo: ketuk ikon `⋮` kanan atas → Izinkan setelan yang dibatasi)*.
2. Masuk ke menu **Notifikasi** → nyalakan **Tampilkan notifikasi**.
3. Kembali ke **Catatan Keuangan → Deteksi notifikasi → Pengaturan akses** → nyalakan **Izinkan akses notifikasi**.

> Panduan bergambar & video 5 langkah tersedia di [Panduan Mengaktifkan Akses Notifikasi](docs/panduan-akses-notifikasi/PANDUAN_AKSES_NOTIFIKASI.md).

---

## Privasi & Keamanan

- **Offline-first & tanpa server pengembang:** Database keuangan disimpan lokal di penyimpanan privat HP.
- **Fitur online 100% opsional & terenkripsi HTTPS:** hanya untuk (1) cek pembaruan APK resmi terverifikasi SHA-256, (2) Cadangan Google Drive pribadi (`drive.appdata` — tidak bisa melihat file lain di Drive, tunduk pada *Google API Services User Data Policy / Limited Use*), dan (3) pembaruan kurs valas/harga emas spot anonim atas permintaan pengguna.
- **Verifikasi keaslian APK:**
  - **Package ID:** `id.veyra.catatankeuangan`
  - **Signer DN:** `CN=Veyra Catatan Keuangan, OU=Mobile, O=Veyra, L=Jakarta, ST=DKI Jakarta, C=ID`
  - **Certificate SHA-256:** `5e6c3bad56d72a58a5e9a0327482380c314dcc9913d8ec84cc19320b9a601798`
- **Kebijakan Privasi:** [PRIVACY_POLICY.md](PRIVACY_POLICY.md).

---

## Dukung Pengembangan (Sukarela)

Catatan Keuangan dibuat **100% gratis, tanpa iklan, dan tanpa fitur berbayar**. Jika aplikasi ini membantumu mengelola keuangan sehari-hari, kamu bisa mendukung pengembangan jangka panjang lewat:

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

- **WhatsApp:** [0821-1769-6469](https://wa.me/6282117696469)
- **Instagram:** [@ughbmm](https://instagram.com/ughbmm)
- **GitHub Issues:** [miftah12345678/catatan-keuangan/issues](https://github.com/miftah12345678/catatan-keuangan/issues)
