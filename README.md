<img width="1340" height="681" alt="image" src="https://github.com/user-attachments/assets/83f15a2f-919a-4659-bd9a-e9d951510cd4" /># catatan-keuangan
## Catatan Keuangan v2.5.0

### Yang Baru
- **Kalender Multi-Tahun (1990–2050) & Siklus Gajian:** Kalender custom sinkron otomatis dengan tanggal HP, pengaturan tanggal mulai siklus bulanan (`1–31`), dan filter Riwayat (`Semua waktu`, `Bulanan`, `Tahunan`, `Rentang`).
- **Wallet 2.0:** Kartu depan lebih lega (`148dp`), pil kaca gelap di belakang nominal kartu belakang, 5 tekstur bahan kartu, pengelompokan otomatis **Kartu e-Money**, opsi **Sertakan di Total Saldo**, dan tombol cepat **Transfer antar-dompet**.
- **Streak Harian & 4 Tema Kartu Pamer:** Streak harian dengan fitur **Hari tanpa jajan**, 3 nyawa pelindung per bulan, dan 4 tema kartu siap bagikan (`Struk`, `Editorial`, `Monolith`, `Kalender`) tanpa menampilkan nominal saldo.
- **CRUD Lengkap & Alat Baru:**
  - **Form Catat:** Quick Chat 1-baris offline, Auto-Favorit 1-ketuk, Mini Kalkulator (`+ − × ÷ =`), tambah kategori inline, tukar arah transfer, dan duplikat transaksi.
  - **Anggaran & Target:** Edit/hapus anggaran + Undo, grafik **Tren Arus Kas 6/12 bulan**, dan **Pos Target Keuangan**.
  - **Tagihan:** Tampilan **Kalender Tagihan** visual, jeda/aktifkan, dan **Urungkan bayar** langsung dari notifikasi pil.
  - **Dompet & Kategori:** Sesuaikan saldo sekarang, pindahkan lalu hapus aman, dan 24 pilihan ikon kategori.
- **Deteksi Notifikasi 119 Aplikasi:** Mencakup bank, e-wallet, syariah (termasuk BYOND by BSI), BPD, dan PayLater dengan pemisahan **Terpasang di perangkat ini** + tombol 1-ketuk **Aktifkan semua**.
- **Auto-Update In-App:** Pembaruan langsung dari aplikasi (HTTPS-only) dengan verifikasi SHA-256 otomatis dan tanda tangan rilis permanen.

### Cara Upgrade dari v2.4.0 (Hanya 1 Kali)
Mulai `v2.5.0`, aplikasi memakai tanda tangan rilis permanen agar pembaruan ke depan bisa langsung menimpa otomatis tanpa hapus aplikasi:
1. Di `v2.4.0`, buka **Pengaturan → Simpan cadangan JSON**.
2. Uninstall `v2.4.0`, lalu pasang APK `v2.5.0`.
3. Buka `v2.5.0`, lalu pilih **Pengaturan → Pulihkan cadangan JSON**.

### Berkas & SHA-256
- `catatan-keuangan-v2.5-arm64-v8a-release.apk` (HP Android modern 64-bit, disarankan)
  `a30c0c482195ef90c3cf5a19b211aa95c3475408d80b7b19e603a2971fc6b0d9`
- `catatan-keuangan-v2.5-armeabi-v7a-release.apk` (HP Android 32-bit)
  `f51c942a1c83b6b7735db4b503ec4834af5534749971a240ba713f914053aafe`
