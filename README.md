# SYAM-SATHORIK-PRO
# Ringkasan Proyek SATHORIK PRO INT

Sistem kasir dan manajemen toko retail/grosir berbasis satu file HTML, dengan penyimpanan cloud Supabase (paket gratis).
Dokumen ini merangkum seluruh pekerjaan dari awal sampai tahap sekarang (Desember 2026).

---

## 1. Gambaran aplikasi

| Peran | Fungsi utama |
|---|---|
| **Creator** (pemilik aplikasi) | Menerbitkan kode lisensi, memantau kapasitas paket gratis, mengelola pengumuman |
| **Pedagang** | Kasir, stok, Buku Kas, laba rugi, antrean pesanan online, pengaturan toko |
| **Pembeli** | Membuka katalog lewat link toko, memesan, membayar, memantau status |

Teknologi: HTML/JS satu file, Tailwind (CDN), Supabase (Postgres + Realtime) di paket **Free**, hosting GitHub Pages.
Tanpa langganan dan tanpa biaya.

---

## 2. Berkas hasil kerja

| Berkas | Isi |
|---|---|
| `index.html` | Aplikasi untuk **pedagang dan pembeli** (tanpa akses Creator) |
| `creator.html` | Halaman **Creator** terpisah (login username + password) |
| `progress/migrasi.sql` | Tambahan kolom dan fungsi database (pembayaran, ongkir, status antar) |
| `progress/migrasi_hemat.sql` | Fungsi penghemat kuota (`bersihkan_data`, jadwal harian) |
| `.github/workflows/keepalive.yml` | Pencegah project Supabase tertidur (GitHub Actions) |
| `progress/CATATAN.txt` | Catatan tahapan kerja |

---

## 3. Riwayat pengerjaan (urut)

### Tahap 1. Membaca dan memahami aplikasi
Aplikasi yang diunggah sudah memiliki kasir (POS), stok, riwayat transaksi, omzet dan piutang, cetak struk 58 mm, mode lokal dan cloud, login lisensi, pesanan online lewat link pembeli, dan panel Creator.

### Tahap 2. Laporan laba rugi dan struk
- Harga **modal** per produk (isi saat tambah produk atau lewat Stok, Harga). Modal dicatat di setiap transaksi, jadi laporan lama tidak berubah bila modal diubah.
- Kartu **Laporan Laba Rugi** di Buku Kas: periode Hari Ini, 7 Hari, Bulan Ini, Semua. Isinya pendapatan, harga pokok, laba kotor, biaya, laba/rugi bersih, margin.
- Catat dan hapus **biaya operasional**; cetak laporan laba rugi.
- **Struk** dengan pratinjau di layar, tombol Cetak dan WhatsApp, untuk pedagang dan pembeli. Pembeli mendapat **Bukti Pesanan** setelah memesan.

### Tahap 3. Bayar tunai interaktif dan hutang
- Jendela pembayaran menggantikan kotak `prompt()` bawaan browser.
- Menampilkan **Kembalian** (uang cukup) atau **Sisa HUTANG** (uang kurang) secara langsung saat mengetik.
- Uang kurang: pembayaran sebagian dicatat, sisa masuk **Daftar Hutang** atas nama pembeli (nama wajib). Tombol Lunasi hanya menagih sisanya.

### Tahap 4. Katalog
- Kategori **bisa dilipat**, kolom cari, **20 barang per kategori** dengan tombol "Muat lebih banyak". Berlaku di sisi pedagang dan pembeli.

### Tahap 5. Halaman login terpisah
- `index.html`: hanya login pedagang (kode lisensi) dan halaman pembeli (link/kode toko). Tidak ada akses Creator; elemen Creator disembunyikan paksa.
- `creator.html`: hanya login Creator dengan **username dan password** (bukan email). Kata sandi disimpan sebagai **hash SHA-256**, tidak ditulis sebagai teks. Kode autentikasi tidak diubah.
- Isian otomatis kata sandi bawaan (`12345`) pada form lama dihapus.

### Tahap 6. Pembayaran, ongkir, status antar (Paket A + B)
**Pedagang**
- Pengaturan: terima COD, rekening/e-wallet, gambar QRIS, ongkir **tarif tetap** atau **ditentukan per pesanan**.
- Kartu pesanan menampilkan WA, alamat, cara bayar, total, dan badge Belum bayar / Menunggu verifikasi / Lunas.
- Tombol: Tentukan Ongkir, Terima Pembayaran, Proses, Siap diambil/diantar, Sedang diantar (nama kurir), Selesai, Kabari WA, Lihat Bukti, Catat Kas, Muat ke POS.
- Notifikasi dan bunyi saat pembeli menekan "Saya sudah bayar".

**Pembeli**
- Form pesan menambah nomor WA, alamat antar, dan cara bayar; keterangan ongkir tampil.
- Total transfer memakai **kode unik 3 digit** agar mudah dicocokkan dengan mutasi rekening.
- Tombol "Saya sudah bayar" dan "+ Foto bukti". Status "lunas" hanya bisa diubah pedagang.
- Status jelas: menunggu, diproses, siap diambil/diantar, **sedang diantar**, selesai; notifikasi dan bunyi saat berubah.

### Tahap 7. Stempel logo di struk
- Logo SYAM SATHORIK menjadi **tanda tangan dan stempel digital** di struk pedagang, struk pembeli, dan bon serah terima lisensi Creator (hitam-putih agar jelas di printer thermal).

### Tahap 8. Penghemat kuota paket gratis
- Foto bukti dihapus otomatis setelah **30 hari**; pesanan lama dihapus setelah **90 hari**. Riwayat transaksi di Buku Kas tidak ikut terhapus.
- Riwayat ke cloud: **31 hari terakhir, maksimal 1.000**; **hutang belum lunas selalu disimpan**.
- Filter Buku Kas: Hari ini / 7 hari / **30 hari terakhir** (default) / Semua.
- Saat menyelesaikan pesanan lunas, aplikasi menawarkan **Catat Kas** lebih dulu.
- Tombol **Bersihkan data lama** di panel Creator; pembersihan harian otomatis juga dijalankan aplikasi pedagang.
- Foto bukti dikecilkan (sekitar 50-80 KB).
- **Keep-alive** lewat GitHub Actions tiap 3 hari agar project tidak tertidur.

### Tahap 9. Pemasangan database (dilakukan lewat konektor Supabase)
Pada project **SATHORIK** (`ypdtvhbyzcjevlhhemjr`), diterapkan dua migrasi dan diverifikasi:
- 9 kolom baru di `pesanan`, 1 kolom baru di `warung`.
- 5 fungsi: `info_bayar`, `lengkapi_pesanan`, `klaim_bayar`, `cek_pesanan2`, `bersihkan_data`.
- `pg_cron` aktif dengan jadwal harian 03:15 UTC (`bersihkan-sathorik`).
- Data yang sudah ada (2 pesanan) tidak berubah.

---

## 4. Alur lengkap yang berlaku sekarang

1. Pedagang mengisi rekening/QRIS dan aturan ongkir di Pengaturan.
2. Pembeli membuka link toko, memilih barang, memilih Ambil/Antar dan cara bayar, lalu mengirim pesanan (juga terkirim ke WhatsApp).
3. Pesanan masuk otomatis ke antrean pedagang dengan notifikasi.
4. Untuk antar dengan ongkir manual, pedagang menekan **Tentukan Ongkir**; total muncul di layar pembeli.
5. Pembeli membayar (transfer/QRIS) lalu menekan **Saya sudah bayar** (opsional foto bukti). COD dibayar saat barang tiba.
6. Pedagang memeriksa mutasi lalu menekan **Terima Pembayaran**.
7. Pedagang memproses: **Proses**, **Siap**, **Sedang diantar**, **Selesai**. Pembeli melihat statusnya otomatis.
8. Pesanan lunas dicatat ke **Buku Kas** (Catat Kas) sehingga masuk laporan laba rugi.

---

## 5. Yang masih perlu dilakukan pengguna

1. Unggah `index.html` dan `creator.html` terbaru ke repository GitHub aplikasi.
2. Buat `.github/workflows/keepalive.yml`, lalu jalankan sekali lewat tab Actions.
3. Uji satu pesanan dari awal sampai akhir di aplikasi yang sudah terunggah.
4. Pertimbangkan mengganti kata sandi Creator (hash di sisi browser bisa ditebak oleh pihak yang melihat sumber halaman; jangan bagikan alamat halaman Creator).

---

## 6. Catatan jujur dan batasan

- Pengujian aplikasi memakai Supabase tiruan di browser tanpa tampilan (headless). Database asli sudah diverifikasi keberadaan kolom dan fungsinya, tetapi **alur pesanan nyata dari ujung ke ujung belum diuji** di HP.
- **Belum dibuat:** struk untuk **pesanan manual** (telepon/datang langsung).
- **Belum ada:** tombol buka/tutup penerimaan pesanan online di sisi pedagang (sisi pembeli sudah mengecek statusnya).
- **Backup/pulihkan data** belum menyertakan harga modal dan biaya.
- Ongkir tidak masuk omzet Buku Kas (hanya harga barang).
- Notifikasi pembeli memakai pengecekan tiap 20 detik; notifikasi pedagang langsung bergantung pada Realtime Supabase.
- Paket gratis Supabase: database 500 MB, trafik keluar 5 GB per bulan, tanpa backup otomatis. Backup manual tetap perlu. Pantau kartu **Kapasitas** di panel Creator.
- Logo pada struk pedagang adalah logo sistem SATHORIK, bukan logo toko masing-masing.
- Kata sandi dan kunci pribadi **tidak** dicantumkan di dokumen ini. Kunci Supabase di aplikasi adalah kunci publik (anon).
