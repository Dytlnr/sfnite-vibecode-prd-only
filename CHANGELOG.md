# Changelog

Catatan perubahan aplikasi ini disusun dari riwayat commit Git lokal. Tanggal dan jam di bawah adalah waktu commit (WIB), sehingga menunjukkan kapan kelompok perubahan dicatat, bukan waktu persis setiap perubahan kecil dibuat.

Setiap perubahan aplikasi yang selesai dikerjakan akan ditambahkan sebagai entri baru setelah implementasi ditinjau. Catatan disusun dari yang terbaru; perubahan dokumentasi dan hasil pengujian dicatat jika memang dilakukan.

## 17 Desember 2026 — Kelengkapan repository untuk pemeriksaan TA

### Ditambahkan

- Link website prototipe dan keterangan lokasi source code PHP/Laravel, migrasi database, serta seeder ditambahkan ke README.
- Kriteria penerimaan disertakan bersama PRD dan changelog.

## 4 Desember 2026 — Satuan kilogram untuk kain

### Ditambahkan

- Form Barang Masuk untuk kain baru menyediakan pilihan satuan kilogram (kg), selain meter dan gulungan.
- Satuan kg ditambahkan ke pilihan satuan barang agar dapat disimpan dan ditampilkan sebagai bagian dari stok.

## 3 Desember 2026 — Format Rupiah pada formulir barang

### Diubah

- Kolom harga pada formulir tambah dan edit barang menampilkan pemisah ribuan Indonesia saat pengguna mengetik, sementara nilai yang dikirim tetap berupa angka agar validasi dan perhitungan tetap berjalan.

## 3 Desember 2026 — Ambang peringatan stok gulungan

### Diubah

- Peringatan stok menipis pada inventori dan dashboard menggunakan batas 1 gulung untuk barang bersatuan Gulungan, sementara satuan lain menggunakan batas 5.
- Keterangan ambang stok pada halaman Daftar Barang diperbarui agar sesuai dengan aturan tersebut.

## 24 November 2026 — Perincian tabel evaluasi

### Diubah

- Tabel 4.2 diperinci per masukan pada Iterasi 2: input kain, pilihan satuan, layanan Maklon sablon, dan pemilihan Jenis Tinta.
- Baris DP pada Tabel 4.2 diperjelas dengan batas minimal 60% dan maksimal 100% sesuai SOP pemilik.
- Tabel 4.3 dilengkapi menjadi 18 skenario dengan hasil aktual; empat skenario baru dicatat sesuai konfirmasi pengguna.

## 23 November 2026 — Form transaksi kasir

### Diubah

- Pilihan Jenis Tinta hanya ditampilkan dan diwajibkan ketika transaksi barang menyertakan jasa sablon. Validasi serta perhitungan biaya tinta mengikuti kondisi yang sama.
- Form penerimaan stok menerima nama barang yang diketik manual. Nama baru otomatis dibuat sebagai item inventori jenis Kain; satuan dapat dipilih antara meter dan gulungan. Satuan jumlah, harga modal, dan riwayat penerimaan mengikuti pilihan tersebut, sedangkan barang terdaftar tetap dapat dicari dan dipilih dari saran.
- Dokumen PRD dan kriteria penerimaan diperbarui untuk mencatat evaluasi pengguna dalam dua iterasi, termasuk masukan tentang pencatatan kain.

### Ditambahkan

- Pilihan jenis pesanan Barang dari stok, Barang + sablon, dan Makloon sablon saja. Pada makloon, data jenis serta jumlah baju disembunyikan; kasir memasukkan total biaya layanan secara manual.
- Makloon dicatat sebagai satu layanan di keranjang dan nota, tanpa mengurangi stok barang.

## 22 November 2026 — 14:23 WIB (`d2a4744`)

### Ditambahkan

- Pencatatan pengeluaran operasional dengan keterangan opsional dan lampiran bukti.
- Ekspor laporan keuangan yang dapat difilter berdasarkan jenis transaksi.
- Rincian laporan penjualan untuk order, item, dan pembayaran.
- Pengelolaan jenis barang dan variannya melalui kategori yang dapat diatur.

### Diubah

- Form transaksi kasir diperjelas dengan petunjuk pemilihan barang dan spesifikasi.
- Nota dan total pesanan diselaraskan dengan rincian order.
- Pengelolaan DP mendukung input nominal maupun persentase. Batas minimal 60% dan maksimal 100% mengikuti SOP yang disampaikan pemilik.
- Penukaran poin dapat dilakukan sebagian dan sisa poin tetap tersimpan.
- Poin transaksi dan riwayat poin dihubungkan dengan pembayaran order sesuai aturan program member.
- Stok disesuaikan dengan perubahan item pada keranjang dan order.

## 11 Oktober 2026 — 10:45–14:03 WIB (`a383464`, `f389417`, `0f2c6a8`)

### Ditambahkan

- Hak akses Kasir dan pembatasan akses berdasarkan peran pengguna.
- Tampilan data piutang untuk membantu kasir meninjau order yang belum lunas.
- Pengingat pembayaran melalui WhatsApp.
- Dukungan lokasi barang sebagai teks yang dapat diatur.

### Diubah

- Alur transaksi kasir dan barang masuk diperbarui agar perubahan jumlah tercermin pada stok.
- Transaksi dapat menggabungkan barang dan jasa sablon dalam satu order.
- Rincian order menyimpan nama produk untuk ditampilkan pada data pesanan dan nota.
- Rekap penjualan dan nota diperbarui, termasuk dukungan nomor WhatsApp pelanggan.

## 10 Oktober 2026 — 22:51 WIB (`72c87db`)

### Diubah

- Antarmuka utama dan halaman dashboard diperbarui.
- Alur transaksi, pengelolaan barang, jenis barang, barang masuk, dan keuangan disempurnakan.
- Halaman laporan penjualan, piutang, pelanggan, dan barang terjual diperbarui.
- Pengelolaan member, penukaran poin, pengaturan poin, pengguna, dan login disesuaikan.
- Data demo dan seeder diperbarui untuk mendukung pengembangan serta pemeriksaan alur aplikasi.

## 21 April 2026 — Proyek SFNite dicatat (`aa2b57a`)

- Proyek Sistem Informasi Kasir dan Manajemen Sablon SFNite Industries mulai dicatat dalam riwayat Git.
- Fitur yang sudah ada pada versi awal menjadi dasar pengembangan berikutnya.

## 4 Februari 2026 — Riwayat repositori awal (`c699999f`)

- Riwayat Git lokal dimulai. Commit ini mendahului commit proyek SFNite Industries.
