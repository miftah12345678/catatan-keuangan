# Kebijakan Privasi — Catatan Keuangan by Veyra

**Pembaruan terakhir:** 29 Desember 2026 (`v3.0.0`)  
**ID Aplikasi:** `id.veyra.catatankeuangan`

## 1. Prinsip Utama (Offline-First & Tanpa Server Pengembang)
**Catatan Keuangan** dirancang sebagai aplikasi pencatat keuangan pribadi *offline-first*. Seluruh transaksi, saldo dompet (IDR & valas), portofolio aset/investasi, anggaran, tagihan, transaksi berulang, target, catatan utang/piutang, aturan pintar, serta preferensi aplikasi disimpan **hanya di penyimpanan privat perangkat Anda** (SQLite lokal). Kami tidak memiliki server pengguna, tidak mewajibkan pembuatan akun, tidak menampilkan iklan, dan tidak memasang SDK pelacak/analitik pihak ketiga.

## 2. Data yang Diproses Secara Lokal di Perangkat
- **Foto & GIF/WebP Kustom (Latar Aplikasi & Kartu Dompet):** Pemilihan gambar menggunakan pemilih media bawaan sistem Android (*Android Photo Picker* / SAF) tanpa meminta izin akses galeri/penyimpanan menyeluruh. Gambar hasil potong disimpan hanya di folder privat aplikasi pada perangkat Anda, tidak ikut disertakan dalam berkas cadangan JSON/Drive, dan tidak pernah dikirim ke internet.
- **Widget Layar Utama & Quick Settings Tile:** Data ringkasan untuk Widget Layar Utama disimpan lokal di penyimpanan privat perangkat (*SharedPreferences*) dan menghormati pengaturan privasi **Sembunyikan nominal saldo** serta **Tampilkan nominal di widget**.
- **Pindai Struk & Batch Share Screenshot (OCR On-Device):** Gambar diproses langsung di memori perangkat menggunakan Google ML Kit Text Recognition lokal. Foto sementara langsung dihapus setelah teks terbaca dan tidak pernah dikirim ke server mana pun.
- **Input Suara ke Quick Chat:** Menggunakan pengenalan ucapan bawaan sistem Android (`RecognizerIntent`) hanya ketika pengguna menekan tombol mikrofon; teks hasil dikembalikan ke formulir lokal tanpa disimpan oleh pengembang.
- **Pindai Kartu e-Money (NFC):** Pembacaan saldo dan riwayat chip berjalan 100% secara lokal lewat sensor NFC perangkat.
- **Laporan PDF Offline & Enkripsi Cadangan (`.veyrabak`):** Pembuatan PDF A4 (`PdfDocument`) serta enkripsi AES-256-GCM / PBKDF2-HMAC-SHA256 berjalan 100% secara lokal di perangkat. Sandi cadangan tidak pernah disimpan atau dikirim ke mana pun.
- **Kunci Privasi (Biometrik & PIN):** Verifikasi sidik jari/wajah ditangani langsung oleh *AndroidX BiometricPrompt*. PIN 6 digit disimpan dalam bentuk hash SHA-256 tergarami (*salted*) lokal dengan perlindungan lockout anti-brute-force dan tidak pernah diekspor.
- **Deteksi Notifikasi (Khusus Edisi Full — Opsional/Opt-In):** Seluruh sumber notifikasi mati secara default. Jika diaktifkan pengguna, penyaringan hanya berjalan di memori perangkat untuk aplikasi bank/e-wallet yang dipilih. Pesan OTP, promo, dan teks mentah notifikasi tidak pernah disimpan maupun dikirim ke internet.

## 3. Fitur Online Opsional (100% Opt-In & HTTPS Terenkripsi)
- **Pembaruan Aplikasi:** Memeriksa manifest resmi (`latest.json`) dan mengunduh APK bertanda tangan yang terverifikasi checksum SHA-256 melalui **HTTPS terenkripsi** (`cleartextTrafficPermitted="false"`) dari `github.com/miftah12345678/catatan-keuangan`. Tidak ada data keuangan atau identitas perangkat yang dikirim.
- **Cadangan Google Drive Pribadi (Opsional — Scope `drive.appdata`):** Jika pengguna menghubungkan akun Google, aplikasi hanya memakai izin minimal `https://www.googleapis.com/auth/drive.appdata` untuk menyimpan dan memulihkan cadangan aplikasi (opsional terenkripsi AES-256-GCM `.veyrabak`) pada folder privat tersembunyi di Google Drive milik pengguna sendiri. Aplikasi **tidak dapat melihat, membaca, atau mengubah berkas lain** di Google Drive pengguna. Penjadwalan otomatis mematuhi pilihan jaringan pengguna (*Hanya Wi-Fi / Data Seluler / Wi-Fi & Data*). Penggunaan informasi yang diterima dari Google API mematuhi [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), termasuk persyaratan *Limited Use*.
- **Kurs Valas & Harga Emas Spot (Opsional):** Hanya aktif bila pengguna meminta pembaruan kurs/harga emas; permintaan berupa `GET` HTTPS anonim ke sumber kurs publik tanpa mengirim saldo, transaksi, atau identitas pengguna.

## 4. Cadangan & Penghapusan Data
Pengguna memegang kendali penuh melalui **Cadangan Google Drive**, **Simpan cadangan (JSON / `.veyrabak`)**, **Impor/Ekspor CSV**, **Laporan PDF Offline**, dan **Reset semua data** di menu Pengaturan. Memutus akun Google Drive menghentikan seluruh jadwal unggah otomatis, dan menghapus aplikasi menghapus seluruh basis data lokal secara permanen.

## 5. Kontak
- **WhatsApp:** [0821-1769-6469](https://wa.me/6282117696469)
- **Instagram:** [@ughbmm](https://instagram.com/ughbmm)
- **Repositori Rilis Resmi:** https://github.com/miftah12345678/catatan-keuangan/issues
