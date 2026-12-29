# Catatan Keuangan by Veyra

**Catatan Keuangan by Veyra** adalah aplikasi pencatat keuangan pribadi untuk Android yang **offline-first, 100% gratis, bebas iklan, dan tanpa akun pengembang**. Dirancang untuk pencatatan harian yang cepat sekaligus pengelolaan keuangan jangka panjang — mulai dari pengeluaran harian, dompet multi-mata uang, kartu kredit, pindai struk & kartu NFC, anggaran, tagihan rutin, utang/piutang, hingga portofolio aset/investasi dan cadangan terenkripsi ke Google Drive pribadi.

> Repositori ini merupakan **saluran distribusi resmi** untuk unduhan APK, pembaruan otomatis, dokumentasi lengkap, panduan pengguna, dan [Kebijakan Privasi](PRIVACY_POLICY.md) **Catatan Keuangan by Veyra**.

[![Rilis Terbaru](https://img.shields.io/github/v/release/miftah12345678/catatan-keuangan?label=Rilis%20Terbaru&color=10B981)](https://github.com/miftah12345678/catatan-keuangan/releases/latest)
[![Total Unduhan](https://img.shields.io/github/downloads/miftah12345678/catatan-keuangan/total?label=Total%20Unduhan&color=2563EB)](https://github.com/miftah12345678/catatan-keuangan/releases)
[![Platform](https://img.shields.io/badge/Platform-Android%207%2B-3DDC84)](#unduh-apk-resmi)
[![Privasi](https://img.shields.io/badge/Data-Offline--First%20%2B%20Drive%20Pribadi-0F766E)](#privasi-izin--keamanan)

---

## Daftar Isi

- [Unduh APK Resmi](#unduh-apk-resmi)
- [Perbandingan Edisi Lengkap vs Ringan](#perbandingan-edisi-lengkap-full-vs-ringan-clean)
- [Peta Navigasi Aplikasi](#peta-navigasi-aplikasi)
- [Rincian Lengkap Seluruh Fitur](#rincian-lengkap-seluruh-fitur)
  - [1. Pencatatan Transaksi & Quick Chat](#1-pencatatan-transaksi--quick-chat)
  - [2. Dompet, Valas & Kartu Fisik 3D](#2-dompet-multi-mata-uang-valas--kartu-fisik-3d)
  - [3. Beranda, Kekayaan Bersih & Spotlight](#3-beranda-kekayaan-bersih--pencarian-spotlight)
  - [4. Riwayat, Kalender Heatmap & Aksi Massal](#4-riwayat-kalender-heatmap--aksi-massal)
  - [5. Analisis: Anggaran, Rekap, Aset & Target](#5-analisis-anggaran-rekap-aset--target)
  - [6. Rutin: Tagihan, Berulang & Utang/Piutang](#6-rutin-tagihan-berulang--utangpiutang)
  - [7. Pindai Struk (OCR), NFC Universal & Deteksi Notifikasi](#7-pindai-struk-ocr-nfc-universal--deteksi-notifikasi)
  - [8. Kalkulator, Widget, App Shortcuts & Quick Settings Tile](#8-kalkulator-widget-app-shortcuts--quick-settings-tile)
  - [9. Cadangan Google Drive, Enkripsi, Impor & Ekspor](#9-cadangan-google-drive-enkripsi-impor--ekspor)
  - [10. Personalisasi, Streak & Keamanan Privasi](#10-personalisasi-streak--keamanan-privasi)
- [Cara Pemasangan & Panduan Penggunaan](#cara-pemasangan--panduan-penggunaan)
- [Privasi, Izin & Keamanan](#privasi-izin--keamanan)
- [Pertanyaan Umum (FAQ)](#pertanyaan-umum-faq)
- [Dukung Pengembangan (Sukarela)](#dukung-pengembangan-sukarela)
- [Kontak & Laporan Bug](#kontak--laporan-bug)

---

## Unduh APK Resmi

Unduh berkas APK versi terbaru (**`v3.0.0`**) langsung dari halaman **[GitHub Releases](https://github.com/miftah12345678/catatan-keuangan/releases/latest)**:

| Edisi | Berkas (`arm64-v8a` — HP Modern) | Ukuran | SHA-256 |
| :--- | :--- |---:| :--- |
| **Lengkap (`full`)** — rekomendasi | `catatan-keuangan-v3.0.0-full-arm64-v8a-release.apk` | 38.5 MB | `ed46bfe68e55516669b61e638902e1c496565769f05534c9cdd971d69158e8b2` |
| **Ringan (`clean`)** — ramah Play Protect | `catatan-keuangan-v3.0.0-clean-arm64-v8a-release.apk` | 38.5 MB | `bf9f29436cb99cbac8d5cb5e802b0f5a7c2201a1875a86cea3494726f243771e` |

> **Bingung pilih arsitektur?** Pilih **`arm64-v8a`** untuk hampir semua HP Android (keluaran 2018 ke atas). Varian 32-bit **`armeabi-v7a`** juga tersedia di halaman Releases:
> - `catatan-keuangan-v3.0.0-full-armeabi-v7a-release.apk` (`32.2 MB`) — SHA-256: `18243d257aec6d5d9b0eac94b9c3dbbbb3f23ca9f3511d2425b087cc76ea0ad6`
> - `catatan-keuangan-v3.0.0-clean-armeabi-v7a-release.apk` (`32.2 MB`) — SHA-256: `e355547de8186861ca9f2e164a49a416288534ebf7ff0d5be3655c8cb8b54bb2`

---

## Perbandingan Edisi Lengkap (`full`) vs Ringan (`clean`)

Kedua edisi memiliki seluruh fitur inti pencatatan, analisis, aset, widget, OCR, NFC, dan Google Drive yang sama. Perbedaannya hanya pada 2 izin sensitif Android:

| Kemampuan | Edisi Lengkap (`full`) | Edisi Ringan (`clean`) |
| :--- | :---: | :---: |
| Seluruh fitur pencatatan, dompet, valas, aset, anggaran, rekap, tagihan, utang, widget, PDF, CSV, Google Drive `.veyrabak`, OCR & NFC | Ya | Ya |
| **Deteksi Notifikasi Otomatis** (119 bank & e-wallet Indonesia) | Ya | Tidak |
| **Auto-Update pasang APK langsung di dalam aplikasi** | Ya | Cek versi & unduh lewat browser |
| **Izin sensitif (`REQUEST_INSTALL_PACKAGES` & `NotificationListener`)** | Ada (sesuai fitur) | **Nol (0 izin sensitif)** |

---

## Peta Navigasi Aplikasi

Antarmuka utama dibagi menjadi **4 tab navigasi + 1 tombol `+` di tengah** agar semua fitur mudah dijangkau satu tangan:

| Tab | Isi & Fungsi Utama |
| :--- | :--- |
| **Beranda** | Kartu Hero **Total Saldo ↔ Kekayaan Bersih**, strip **Aman Dipakai**, **Pencarian Global Spotlight**, tumpukan **Kartu Dompet 3D**, ringkasan **Kartu Kredit**, **Streak**, dan 5 transaksi terakhir. |
| **Riwayat** | Seluruh riwayat transaksi dalam mode **Daftar** maupun **Kalender Heatmap**, filter berlapis, pencarian nominal pintar, ringkasan filter langsung, dan tekan-lama **Aksi Massal**. |
| **`+` (Tengah)** | Lembar catat cepat: **Quick Chat + Input Suara**, form manual lengkap, **Pindai Struk (OCR)**, **Pindai Kartu NFC**, **Kalkulator & Patungan**, dan tombol `+ Lagi` untuk input beruntun. |
| **Analisis** | Tiga sub-bagian terpadu: **Anggaran** (Burn-Rate & Auto-Carry), **Rekap** (5 rentang + Donut Chart + tren arus kas), serta **Aset & Target** (Portofolio Emas/Deposito/Investasi & Target Tabungan). |
| **Rutin** | Tiga sub-bagian keuangan berkala: **Tagihan** (jatuh tempo & pengingat), **Berulang** (Gaji & Auto-Transfer otomatis), serta **Utang/Piutang** beserta riwayat cicilan. |

---

## Rincian Lengkap Seluruh Fitur

### 1. Pencatatan Transaksi & Quick Chat
- **Lengkap & Cepat:** Mendukung **Pengeluaran**, **Pemasukan**, dan **Transfer antar dompet** (termasuk pencatatan **biaya admin transfer** terpisah secara otomatis).
- **Quick Chat Bahasa Indonesia Alami:** Cukup ketik kalimat santai seperti:
  - `makan siang 35rb gopay #kerja`
  - `kopi 2x18000 qris bca jam 14.30`
  - `gaji 5,5jt mandiri` atau `donasi dari teman 50rb`
  - Mendukung aritmetika ringkas (`2x15000`, `50rb-5rb`, `Rp 25.000,-`, `1,5jt`), auto-tebak kategori & dompet, serta chip **+ Buat kategori** langsung dari pratinjau.
- **Input Suara (*Voice-to-Quick-Chat*):** Tekan ikon mikrofon untuk mendikte transaksi dalam Bahasa Indonesia dan langsung diproses oleh Quick Chat.
- **Form Kategori Terpadu:** Tambah kategori baru langsung dari lembar `+` maupun Anggaran dengan pilihan **24 ikon** + saran ikon otomatis.
- **Waktu Transaksi Opsional:** Pilih tanggal, jam, menit, hingga detik (preset cepat, real-time, atau atur manual) sehingga urutan transaksi di hari yang sama selalu akurat.
- **Tag `#` & Pecah Transaksi (*Split*):** Tambahkan banyak `#tag` bebas pada satu transaksi, atau pecah 1 struk belanja ke beberapa kategori sekaligus.
- **Aturan Pintar Lokal & Penjaga Duplikat:** Buat aturan otomatis (*"jika catatan mengandung X → masuk kategori Y & dompet Z"*) serta peringatan otomatis bila terdeteksi transaksi kembar dalam `<3` menit.
- **Mode `+ Lagi`:** Simpan lalu langsung bersiap mencatat transaksi berikutnya tanpa menutup lembar.

### 2. Dompet, Multi-Mata Uang (Valas) & Kartu Fisik 3D
- **Semua Jenis Dompet:** Tunai, Rekening Bank, E-Wallet, **Kartu Kredit** (limit, tanggal cetak/jatuh tempo, & 1-ketuk bayar tagihan), Kartu e-Money/Transportasi, dan **Dompet Valas**.
- **Multi-Mata Uang (Valas):** Mendukung IDR, USD, SGD, EUR, JPY, MYR, AUD, GBP, SAR, dan lainnya. Nilai dompet valas otomatis dikonversi ke IDR menggunakan kurs `base=USD` presisi 6 desimal lewat tombol **Sinkronkan**, lengkap dengan opsi **kunci kurs manual**.
- **227 Logo Resmi & Kartu Fisik 3D:** Mengenali logo bank, e-wallet, kartu transportasi, dan layanan di Indonesia secara otomatis. Kartu dompet mendukung efek **tilt 3D pegas** dan **9 pilihan tema**: Otomatis sesuai brand, 7 gaya preset, serta **Foto/GIF Kustom** dengan editor potong/zoom/putar 90°.
- **Atur Urutan & Kontrol Saldo:** Susun urutan dompet dan kategori sesuka hati (seret atau tombol naik/turun), arsipkan dompet lama tanpa menghapus riwayat, atau kecualikan dompet tertentu dari total saldo kas.

### 3. Beranda, Kekayaan Bersih & Pencarian Spotlight
- **Dual-Mode Hero (Tersimpan Lintas Sesi):** Ketuk kartu utama di Beranda untuk beralih antara **Total Saldo** (uang kas siap pakai) dan **Kekayaan Bersih (*Net Worth*)** yang menghitung kas + aset investasi + target − kewajiban secara jujur (tanpa penghitungan ganda limit kartu kredit). Saat di mode *Total Saldo*, tampil strip ringkas 1-ketuk yang menunjukkan total kekayaan bersih beserta nilai asetmu.
- **Aman Dipakai (*Safe-to-Spend*):** Menunjukkan sisa dana yang aman dibelanjakan setelah menyisihkan tagihan jatuh tempo dan alokasi target.
- **Pencarian Global Spotlight:** Cari transaksi, dompet, tagihan, utang/piutang, target, aset, hingga jalan pintas fitur dari satu kotak pencarian di Beranda.
- **Mode Sembunyikan Nominal Saldo:** 1 ketuk untuk menyamarkan seluruh angka uang menjadi `Rp ••••••` di layar, widget, ringkasan bagikan, hingga ekspor PDF.
- **Dynamic Island Interaktif:** Menampilkan konfirmasi aksi, pengingat cadangan berkala, dan peringatan *Silent-Death Guard* bila OS memutus layanan notifikasi.

### 4. Riwayat, Kalender Heatmap & Aksi Massal
- **Daftar & Kalender Heatmap:** Lihat riwayat dalam daftar harian yang dikelompokkan rapi atau beralih ke **Kalender Heatmap** bulanan untuk melihat hari paling boros dan hari tanpa pengeluaran sekilas.
- **Filter Lengkap & Pencarian Nominal Pintar:** Saring berdasarkan rentang waktu, dompet, kategori, jenis transaksi, tag, kata kunci, maupun nominal/rentang angka. Ringkasan total masuk/keluar/selisih langsung terhitung sesuai hasil filter.
- **Ringan untuk 10.000+ Transaksi:** Agregasi dan paginasi berjalan langsung di mesin SQLite dengan indeks komposit agar scroll tetap mulus walau data bertahun-tahun.
- **Aksi Massal (*Bulk Actions*):** Tekan lama transaksi di Riwayat untuk memilih banyak catatan sekaligus — lalu ubah kategori, pindah dompet, tambah tag, atau hapus dalam sekali aksi.

### 5. Analisis: Anggaran, Rekap, Aset & Target
- **Anggaran Cerdas:** Tetapkan batas pengeluaran bulanan per kategori dengan peringatan otomatis saat pemakaian mencapai **80%** dan **>100%**, proyeksi **Burn-Rate** (perkiraan habis di tanggal berapa), serta **Auto-Carry** untuk menyalin batas anggaran dari bulan sebelumnya.
- **Rekap 5-Rentang & Grafik Interaktif:** Bandingkan pemasukan, pengeluaran, dan selisih untuk **Hari Ini, Minggu Ini, Bulan Ini, Tahun Ini, dan Keseluruhan**. Dilengkapi **Donut Chart interaktif** (ketuk irisan kategori untuk melihat detail transaksi), grafik tren arus kas, dan tombol ekspor CSV atau ringkasan teks.
- **Portofolio Aset & Investasi:** Catat **Emas** (satuan gram, harga real-time per gram via tombol **Sinkronkan**, kalkulasi otomatis gram ↔ modal), **Deposito** (kalkulasi estimasi bunga bersih potong pajak 20% + pengingat jatuh tempo), **Reksa Dana**, **SBN/Obligasi**, **Saham**, dan aset lainnya.
  - Mendukung **Edit Aset**, pencatatan mutasi (Beli/Tambah, Jual/Cair, Perbarui Nilai/Buyback), serta **deteksi & migrasi 1-ketuk Dompet lama → Aset** agar tidak terjadi penghitungan ganda tanpa menghapus riwayat transfer lama.
- **Target Keuangan:** Buat target tabungan (dana darurat, gadget, liburan, dll.) dengan pantauan progres persentase dan setoran langsung dari dompet.

### 6. Rutin: Tagihan, Berulang & Utang/Piutang
- **Tagihan Berkala:** Catat tagihan bulanan/tahunan (listrik, internet, cicilan, langganan), pantau estimasi total beban tahunan, bayar dengan **nominal tetap maupun variabel**, dan aktifkan **pengingat notifikasi lokal** sebelum jatuh tempo.
- **Transaksi Berulang:** Otomatiskan pencatatan **Gaji**, uang masuk rutin, pengeluaran tetap, atau **Auto-Transfer** terjadwal.
- **Utang & Piutang:** Catat daftar utang dan piutang beserta jatuh tempo, lakukan pembayaran **cicilan bertahap** yang terhubung ke dompet, dan dilindungi **Undo utuh** jika terhapus tidak sengaja (termasuk seluruh riwayat cicilannya).

### 7. Pindai Struk (OCR), NFC Universal & Deteksi Notifikasi
- **Pindai Struk Belanja (OCR On-Device):** Ambil foto dari kamera, pilih dari galeri, atau **Bagikan (*Share*) hingga 10 gambar struk sekaligus** dari galeri/WhatsApp langsung ke aplikasi. Memakai praproses grayscale/auto-contrast 2-pass untuk struk thermal buram, membaca total, daftar item, jam, metode bayar, dan nomor referensi — bisa diedit & diproses ulang sebelum simpan 1 ketuk.
- **Pindai Kartu NFC Universal Indonesia:** Tempel kartu di belakang HP untuk membaca saldo dan riwayat chip **KMT KAI (FeliCa), Mandiri e-Money, BCA Flazz, BNI TapCash, BRI BRIZZI, JakCard/JakLingko, MRT, dan kartu EMV Contactless** dengan perlindungan anti-pencatatan ganda 4 lapis serta halaman diagnostik kartu.
- **Deteksi Notifikasi Anti-Promo 119 Bank & E-Wallet *(Edisi Lengkap `full`)*:** Membaca notifikasi transaksi masuk/keluar dari 119 aplikasi perbankan, e-wallet, dan pembayaran Indonesia secara lokal di RAM, dilengkapi penyaring ketat anti-promo/OTP/iklan, status kesehatan 3-lapis, tombol perbaikan layanan, dan **Silent-Death Guard** di Dynamic Island.

### 8. Kalkulator, Widget, App Shortcuts & Quick Settings Tile
- **Kalkulator Keuangan & Patungan (*Split Bill*):** Keypad numerik gaya iOS lengkap dengan tombol `000`, `%`, dan operator `+ − × ÷`. Hasil perhitungan bisa langsung dimasukkan ke transaksi baru atau dipakai menghitung **Patungan (*Split Bill*)** (bagi rata, pajak/servis, & pembagian per orang).
- **3 Widget Layar Utama Android:**
  1. **Ringkasan Keuangan (`4×2`):** tampilkan saldo, pemasukan/pengeluaran bulan ini, dan akses cepat (menghormati mode *Sembunyikan Saldo*).
  2. **Aksi Cepat (`4×1`):** tombol instan ke Catat, Pindai Struk, Pindai NFC, dan Kalkulator.
  3. **Kalkulator Rupiah (`4×3`):** hitung cepat langsung di layar utama HP lalu kirim hasil ke catatan.
- **4 App Shortcuts & Quick Settings Tile:** Tahan ikon aplikasi untuk pintasan langsung (**Catat, Struk, NFC, Rekap**), atau pasang ubin **Catat Cepat** di panel Quick Settings Android untuk mencatat dari layar mana pun.

### 9. Cadangan Google Drive, Enkripsi, Impor & Ekspor
- **Cadangan Google Drive Pribadi (`drive.appdata`):** Berjalan langsung antara HP-mu dan folder privat aplikasi di Google Drive milikmu sendiri — **tanpa server pengembang** dan tidak bisa melihat file Drive lain. Mendukung **pilih & ganti akun Google**, jadwal otomatis (**Harian / Mingguan / Bulanan**), kebijakan jaringan (**Hanya Wi-Fi / Data Seluler / Wi-Fi & Data**), fallback pengelola berkas (SAF), serta tombol **Pulihkan dari Google Drive** langsung di layar sambutan HP baru.
- **Enkripsi End-to-End `.veyrabak`:** Lindungi berkas cadangan lokal maupun Google Drive dengan sandi pribadimu menggunakan kompresi GZIP + **PBKDF2-HMAC-SHA256 (100.000 iterasi)** + **AES-256-GCM**.
- **Auto-Backup Snapshot Lokal:** Menyimpan otomatis hingga **5 snapshot mingguan terkompresi** secara bergilir di ruang privat perangkat.
- **Impor CSV Pintar:** Pindahkan catatan lama dari Excel, Google Sheets, atau aplikasi keuangan lain dengan deteksi otomatis pemisah `,` atau `;`, pratinjau baris, pemetaan kolom, dan pencegahan duplikat.
- **Ekspor Laporan PDF Offline & CSV:** Buat **Laporan Keuangan PDF A4 100% offline** (ringkasan, rincian kategori, dan tabel transaksi — tetap menghormati mode *Sembunyikan Saldo*) atau ekspor berkas **CSV / JSON** kapan saja.

### 10. Personalisasi, Streak & Keamanan Privasi
- **Tema & Foto/GIF Kustom:** Mode Terang, Gelap, atau Ikuti Sistem; **8 pilihan warna aksen**; **7 gaya latar** termasuk Aurora, Fluted Glass, dan **Foto/GIF Kustom** yang tampil menyeluruh di keempat tab utama, lengkap dengan editor potong/zoom/putar 90° serta slider **Gelapkan** dan **Blur**.
- **Streak Konsistensi (Level 1–12):** Bangun kebiasaan mencatat setiap hari hingga Level 12. Tersedia fitur **Hari Tanpa Pengeluaran** untuk menjaga rantai agar tidak putus pada hari tanpa belanja (tidak menambah hitungan +1, maksimal 2 hari beruntun / 6 kali per bulan), serta **5 template kartu bagikan Streak** (termasuk tema *Api*) tanpa menampilkan nominal saldo.
- **Kunci Privasi & Kesehatan Data:** Lindungi aplikasi dengan **Sidik Jari / Wajah (Biometrik)** dan **PIN 6 digit** dengan **jeda kunci 5 menit** saat keluar aplikasi, bypass aman ketika membuka kamera/galeri internal, **lockout anti-brute-force** bila PIN salah berulang kali, opsi *Lindungi Layar di Recent Apps* (`FLAG_SECURE`, default mati agar mudah tangkap layar), **Pencarian Pengaturan**, serta menu **Kesehatan Data & Diagnostik**.

---

## Cara Pemasangan & Panduan Penggunaan

### 1. Memasang atau Memperbarui APK
1. Unduh berkas APK dari [GitHub Releases terbaru](https://github.com/miftah12345678/catatan-keuangan/releases/latest).
2. Buka berkas APK melalui pengelola berkas Android, izinkan *Pasang aplikasi tidak dikenal* jika diminta, lalu ketuk **Pasang**.
3. **Memperbarui dari `v2.8.0` / `v2.9.0` ke `v3.0.0`:** cukup pasang APK baru **menimpa versi lama tanpa menghapus aplikasi** agar seluruh data lokal tetap utuh.
4. **Pindah ke HP baru:** buat cadangan terlebih dahulu di HP lama (lewat Google Drive atau ekspor `.veyrabak`/JSON), pasang aplikasi di HP baru, lalu ketuk **Pulihkan dari Google Drive** atau impor berkas cadanganmu.

### 2. Memasang Widget & Quick Settings Tile
- **Widget Layar Utama:** Tekan dan tahan area kosong di layar utama HP → **Widget** → cari **Catatan Keuangan** → pilih `Ringkasan 4×2`, `Aksi Cepat 4×1`, atau `Kalkulator Rupiah 4×3`.
- **Quick Settings Tile:** Tarik panel cepat Android dari atas → ketuk **Edit** → seret ubin **Catat Cepat** ke panel aktif.

### 3. Mengaktifkan Akses Notifikasi Jika Dibatasi Android *(Edisi Lengkap `full`)*
Pada Android 13–15 serta MIUI/HyperOS, sistem membatasi tombol **Izinkan akses notifikasi** untuk aplikasi di luar Play Store:
1. Tahan ikon **Catatan Keuangan** → **Info apl** → gulir ke bawah → aktifkan **Izinkan setelan yang dibatasi** *(di Samsung/Pixel/OPPO/Vivo: ketuk ikon `⋮` kanan atas → Izinkan setelan yang dibatasi)*.
2. Masuk ke menu **Notifikasi** → aktifkan **Tampilkan notifikasi**.
3. Kembali ke **Catatan Keuangan → Deteksi notifikasi → Pengaturan akses** → aktifkan **Izinkan akses notifikasi**.

> Panduan bergambar & video 5 langkah tersedia di [Panduan Mengaktifkan Akses Notifikasi](docs/panduan-akses-notifikasi/PANDUAN_AKSES_NOTIFIKASI.md).

---

## Privasi, Izin & Keamanan

### Prinsip Data & Koneksi Internet
- **Offline-first & tanpa server pengembang:** Seluruh database keuangan tersimpan lokal di penyimpanan privat Android. Tidak ada pendaftaran akun pengembang, tidak ada iklan, dan tidak ada pengiriman data transaksi ke server pihak ketiga.
- **Koneksi internet 100% opsional & terenkripsi HTTPS**, hanya dipakai saat:
  1. Memeriksa pembaruan APK resmi terverifikasi SHA-256.
  2. Menggunakan **Cadangan Google Drive Pribadi (`drive.appdata`)** atas pilihan pengguna — aplikasi hanya mengakses folder tersembunyi miliknya sendiri, tidak dapat melihat/membaca/mengubah file lain di Google Drive, dan tunduk pada *Google API Services User Data Policy (Limited Use)*.
  3. Mengambil pembaruan kurs valas dan harga emas saat kamu menekan tombol **Sinkronkan**.

### Transparansi Izin Aplikasi
- **Nol izin penyimpanan/galeri lama (`READ_EXTERNAL_STORAGE` / `READ_MEDIA_IMAGES`):** Pemilihan foto, GIF, berkas cadangan, CSV, dan PDF seluruhnya memakai Android Photo Picker & Storage Access Framework (SAF) yang hanya membuka satu berkas pilihanmu.
- **Nol izin kontak/akun (`GET_ACCOUNTS`):** Pemilihan akun Google memakai pemilih akun sistem Android.
- **Kamera, Mikrofon, NFC, & Notifikasi:** Hanya digunakan saat kamu membuka fitur terkait (Pindai Struk, Input Suara, Pindai NFC, dan Pengingat Tagihan).

### Verifikasi Keaslian APK Resmi
Pastikan berkas APK yang kamu pasang cocok dengan identitas penandatangan resmi berikut:
- **Package ID:** `id.veyra.catatankeuangan`
- **Signer DN:** `CN=Veyra Catatan Keuangan, OU=Mobile, O=Veyra, L=Jakarta, ST=DKI Jakarta, C=ID`
- **Certificate SHA-256:** `5e6c3bad56d72a58a5e9a0327482380c314dcc9913d8ec84cc19320b9a601798`
- **Kebijakan Privasi Lengkap:** [PRIVACY_POLICY.md](PRIVACY_POLICY.md).

---

## Pertanyaan Umum (FAQ)

- **Apakah semua fitur benar-benar gratis?**
  Ya, 100% gratis tanpa iklan, tanpa langganan, dan tanpa fitur terkunci.
- **Kenapa muncul peringatan Google Play Protect saat memasang APK?**
  Peringatan tersebut adalah perilaku standar Android untuk APK yang diunduh langsung dari luar Play Store. Kamu dapat memilih **Edisi Ringan (`clean`)** yang bebas izin sensitif dan memverifikasi SHA-256 APK menggunakan tabel di atas.
- **Apakah data saya aman jika HP hilang atau ganti HP?**
  Aktifkan **Cadangan Google Drive Pribadi** (dengan jadwal otomatis & enkripsi `.veyrabak`) atau simpan berkas cadangan lokal secara berkala. Saat pindah HP, seluruh catatan, dompet, aset, tagihan, dan utang bisa dipulihkan dalam sekali ketuk.
- **Sebelumnya saya mencatat emas/investasi sebagai dompet biasa, bagaimana cara pindah ke fitur Aset agar tidak terhitung ganda?**
  Tambahkan asetmu di `Analisis → Aset & Target` menggunakan sumber **Pindah dari dompet lama** (atau ketuk banner **Arsipkan dompet lama** bila terdeteksi nama yang sama). Riwayat transfer lama tetap utuh di Riwayat, sedangkan saldo tidak dihitung dua kali di Kekayaan Bersih.

---

## Dukung Pengembangan (Sukarela)

**Catatan Keuangan by Veyra** dibangun dan dirawat secara mandiri agar tetap gratis dan nyaman dipakai semua orang. Jika aplikasi ini membantu keuanganmu sehari-hari, dukungan sukarela dapat disalurkan melalui:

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

> Seluruh fitur tetap 100% gratis tanpa syarat apa pun. Terima kasih banyak atas dukungannya!

---

## Kontak & Laporan Bug

Menemukan bug, kendala perangkat, atau punya ide fitur? Hubungi langsung melalui:

- **WhatsApp:** [0821-1769-6469](https://wa.me/6282117696469)
- **Instagram:** [@ughbmm](https://instagram.com/ughbmm)
- **GitHub Issues:** [miftah12345678/catatan-keuangan/issues](https://github.com/miftah12345678/catatan-keuangan/issues)
