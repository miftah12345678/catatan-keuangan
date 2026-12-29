# Kebijakan Privasi — Catatan Keuangan by Veyra

**Pembaruan terakhir:** 28 Desember 2026 (`v2.9.0`)  
**ID Aplikasi:** `id.veyra.catatankeuangan`

## 1. Prinsip Utama (100% Lokal di Perangkat)
**Catatan Keuangan** dirancang sebagai aplikasi pencatat keuangan pribadi *offline-first*. Seluruh transaksi, saldo dompet, anggaran, tagihan, target, catatan utang/piutang, serta preferensi aplikasi disimpan **hanya di penyimpanan privat perangkat Anda** (SQLite lokal). Kami tidak memiliki server pengguna, tidak mewajibkan pembuatan akun, tidak menampilkan iklan, dan tidak memasang SDK pelacak/analitik pihak ketiga.

## 2. Data yang Diproses Secara Lokal di Perangkat
- **Foto & GIF/WebP Kustom (Latar Aplikasi & Kartu Dompet):** Pemilihan gambar menggunakan pemilih media bawaan sistem Android (*Android Photo Picker* / SAF) tanpa meminta izin akses galeri/penyimpanan menyeluruh. Gambar hasil potong disimpan hanya di folder privat aplikasi pada perangkat Anda, tidak ikut disertakan dalam berkas cadangan JSON, dan tidak pernah dikirim ke internet.
- **Widget Layar Utama Android:** Data ringkasan untuk Widget Layar Utama (saldo, keluar/masuk hari ini, streak, dan kalkulator) disimpan secara lokal di penyimpanan privat perangkat (*SharedPreferences*). Widget menghormati pengaturan privasi **Sembunyikan nominal saldo** dan **Tampilkan nominal di widget**, serta menyediakan widget **Aksi Cepat Tanpa Saldo**.
- **Pindai Struk & Bagikan Screenshot (OCR On-Device):** Gambar diproses langsung di memori perangkat menggunakan Google ML Kit Text Recognition lokal. Foto kamera sementara langsung dihapus segera setelah teks terbaca dan tidak pernah dikirim ke server mana pun.
- **Pindai Kartu e-Money (NFC):** Pembacaan saldo dan riwayat chip berjalan 100% secara lokal lewat sensor NFC perangkat. Data UID dan sidik jari transaksi hanya dipakai di perangkat untuk mencegah pencatatan ganda.
- **Kunci Privasi (Biometrik & PIN):** Verifikasi sidik jari/wajah ditangani langsung oleh sistem keamanan Android (*AndroidX BiometricPrompt*). PIN 6 digit disimpan dalam bentuk hash SHA-256 tergarami (*salted*) di perangkat dan tidak pernah disertakan dalam berkas cadangan JSON.
- **Deteksi Notifikasi (Khusus Edisi Full — Opsional/Opt-In):** Seluruh sumber notifikasi mati secara default. Jika pengguna secara sadar mengaktifkan izin Akses Notifikasi, penyaringan hanya berjalan di memori perangkat untuk aplikasi bank/e-wallet yang dipilih pengguna. Pesan OTP, kode verifikasi, promo, dan teks mentah notifikasi tidak pernah disimpan maupun dikirim ke internet.

## 3. Akses Internet Terbatas (Hanya Pembaruan Aplikasi)
Akses internet hanya digunakan untuk memeriksa ketersediaan versi terbaru (`latest.json`) dan mengunduh berkas APK resmi (terverifikasi checksum SHA-256) melalui koneksi **HTTPS terenkripsi** (`cleartextTrafficPermitted="false"`) dari repositori rilis resmi GitHub (`github.com/miftah12345678/catatan-keuangan`). Tidak ada data keuangan, identitas perangkat, atau isi notifikasi yang dikirim saat memeriksa pembaruan.

## 4. Cadangan & Penghapusan Data
Pengguna memegang kendali penuh atas datanya melalui fitur **Simpan cadangan (JSON)**, **Ekspor CSV**, dan **Reset semua data** di menu Pengaturan. Menghapus aplikasi akan menghapus seluruh basis data dan berkas media lokal secara permanen.

## 5. Kontak
Untuk pertanyaan privasi, dukungan pengguna, atau pelaporan masalah keamanan, hubungi pengembang melalui:
- **WhatsApp:** [0821-1769-6469](https://wa.me/6282117696469)
- **Instagram:** [@ughbmm](https://instagram.com/ughbmm)
- **Repositori Rilis Resmi:** https://github.com/miftah12345678/catatan-keuangan/issues
