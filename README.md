📦 **SIMPANJI**

SIMPANJI (Sistem Manajemen Gudang dan Persediaan) adalah aplikasi dasbor berbasis R Shiny yang dirancang untuk membantu pelaku Usaha Mikro, Kecil, dan Menengah (UMKM) dalam mendigitalisasi pengelolaan persediaan barang. Aplikasi ini menyediakan fitur pemantauan stok secara *real-time*, peringatan batas stok kritis, serta pelacakan nomor seri (*serial number*) untuk meminimalkan risiko operasional seperti kelebihan stok (*overstock*) atau kekosongan barang (*stockout*).

📝 **Manajemen Master Barang (Inventory)**

* Buka menu Master Barang dan pilih sub-menu Tambah Inventory.


* Masukkan detail barang meliputi Kode Barang, Nama Barang, Lokasi Gudang, Kategori, Harga, Stock Awal, dan Batas Minimal Stock.


* Klik tombol "Simpan Data".


* Aplikasi akan menyimpan data tersebut ke dalam sistem sebagai master barang.



🔄 **Transaksi Stok Barang**

* **Barang Masuk (Inbound):** Buka tab Transaksi Stok, pilih nama barang pada kotak "Input Barang Masuk", masukkan jumlah barang, lalu klik "Proses Masuk".


* **Barang Keluar (Outbound):** Pada kotak "Input Barang Keluar", pilih nama barang dan masukkan jumlah barang yang keluar, lalu klik "Proses Keluar".


* Sistem secara otomatis akan memvalidasi transaksi dan menolak proses jika jumlah barang keluar melebihi ketersediaan fisik stok di gudang.



🔍 **Pelacakan Serial Number**

* Pilih menu Serial Number untuk melacak barang yang bernilai tinggi atau membutuhkan garansi.


* Masukkan nomor seri unik barang pada sub-menu "Input Serial".


* Pantau daftar nomor seri yang tersimpan melalui sub-menu "List Serial".



📊 **Dasbor Analitik dan Pelaporan**

* Buka halaman Dashboard untuk melihat visualisasi indikator kinerja utama (KPI), grafik batang tren persediaan, grafik donat proporsi kategori barang, serta tabel peringatan batas stok kritis.


* Buka menu Laporan untuk melihat rekapitulasi data persediaan barang yang akurat dan terstandardisasi.


* Laporan ini juga secara otomatis menghitung nilai persediaan (berdasarkan perkalian harga dan stok) guna mendukung efisiensi proses audit serta *stock opname*.
