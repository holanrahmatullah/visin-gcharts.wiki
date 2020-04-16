# Visualisasi Informasi
Visualisasi data merupakan representasi visual dan teknik interaksi dengan memanfaatkan indera penglihatan manusia yang diolah dalam pikiran sehingga memungkinkan pengguna dapat melihat, menjelajahi, dan memahami sejumlah besar informasi sekaligus. Visualisasi informasi membantu pengguna untuk memperoleh pengetahuan melalui berbagai macam variabel data yang disajikan dalam bentuk grafis. kita akan membuat porjek sederhana seperti gambar berikut:
![1](https://user-images.githubusercontent.com/56098129/79423055-28b03c00-7fe8-11ea-994b-310141c50c9d.PNG)
Untuk Apa Visualisasi Data? Manfaat dari visualisasi data diantaranya adalah:
* Memudahkan pengguna melihat, menjelajahi, dan memahami sejumlah informasi sekaligus. 
* Membantu pengguna untuk memperoleh pengetahuan baru tentang sebuah proses.
* Membantu pengguna untuk menentukan keputusan.

Framework yang digunakan pada visualisasi data ini adalah:
 • Codeigniter v3.1.11 (PHP Framework)
 • Uikit v3.4.0 (UI Framework)
 • Google Charts (Visualization Framework)

## 1. Codeigniter
Codeigniter merupakan perangkat lunak dengan sumber daya terbuka (open source) yang dapat digunakan oleh pengembang dalam membangun aplikasi berbasis server menggunakan bahasa PHP. Codeigniter dapat diperoleh dengan cara mengunduh di website resminya. Instalasi codeigniter dilakukan dengan cara:
* Unduh file master Codeigniter v3.1.11
* Extrak file CI dan letakkan folder CI pada folder htdocs Xampp. Nama folder yang kita gunakan adalah visin-gcharts.
* Pastikan Xampp sudah berjalan dan akses melalui browser ke alamat localhost/visin-gcharts.

![2](https://user-images.githubusercontent.com/56098129/79423057-28b03c00-7fe8-11ea-846c-99171463ab6a.PNG)

## 2. Instalasi Ukit
Uikit merupakan framework User Interface (UI) yang akan kita gunakan untuk membuat elemen-elemen desain seperti card dan layout. Uikit menyediakan file CSS dan Javascript yang dapat kita integrasikan pada project Codeigniter. Berikut ini adalah langkah untuk mengintegrasikan Uikit kedalam Codeigniter:
1. Unduh Uikit dari web resmi. Versi yang kita gunakan adalah Uikit Versi 3.
2. Buat folder pada proyek Codeigniter dengan nama vendor. Simpan folder CSS dan JS dari Uikit kedalam folder vendor/uikit/.
3. Buka file application/config/autoload.php dan cari baris kode $autoload['helper']=array(). Update menjadi $autoload['helper']=array('url') agar fungsi-fungsi berkaitan dengan URL dan URI dapat berfungsi seperti base_url()
![3](https://user-images.githubusercontent.com/56098129/79423058-2948d280-7fe8-11ea-99b8-05b04804404c.PNG)

## Instalasi Google Charts
Google Charts merupakan framework visualisasi data. Berisi grafik-grafik yang dapat digunakan secara mudah untuk memvisualkan data. Google Charts tidak menyediakan file-file yang harus disimpan dalam file lokal kita, tapi menyediakan tautan librari yang dapat diintegrasikan kedalam proyek Codeigniter. Ikuti langkah berikut untuk memasang Google Charts kedalam Codeigniter.

1. Lampirkan tautan librari Javascript pada elemen head. Update file application/views/visin.php:

![B](https://user-images.githubusercontent.com/56098129/79426192-fa812b00-7fec-11ea-9b08-c5a187a2e0d5.PNG)

## Menyusun Problem Statement
Berdasarkan data row yang sudah kita peroleh, problem statement dapat kita susun. Problem statement yang mungkin diperoleh dari data row terebut diantaranya adalah:
1. Bagaimana data penjualan berdasarkan region.
2. Bagaimana data penjualan berdasdarkan sales.
3. Bagaimana data penjualan berdasarkan produk.
4. Bagaimana data penjualan berdasarkan bulan di tahun tertentu.

Problem statement tidak terbatas seperti yang dicontohkan diatas. Penentuan problem statement sangat dipengaruhi oleh target pengguna. Oleh sebab itu, sebaiknya kita menentukan target pengguna terlebih dahulu dan juga melakukan wawancara untuk memperoleh problem statement yang tepat.

Data penjualan kita peroleh dari variabel Units untuk setiap item yang terjual. Oleh sebab itu pada tahap berikutnya kita perlu untuk menentukan algoritma agar diperoleh akumasi jumlah units berdasarkan kategori yang kita tentukan.

### Data Penjualan Berdasarkan Region
* Format Tabulasi 
Format tabulasi yang kita harapkan adalah:
Central	n
West	n
East	n

* Algoritma Konversi
Berdasarkan format data json yang ada, kita perlu untuk mengkonversi sehingga menjadi tabulasi yang diharapkan. Ikuti algoritma berikut untuk membuatnya:

1. Buatlah variabel array C.
2. Lakukan perulangan untuk setiap data.
3. Jika belum terdapat region yang sama didalam C simpan variabel region dan unit.
4. Jika terdapat region yang sama dalam C maka jumlahkan unit.
Algoritma diatas kita konversi dalam PHP:

### Menentukan Layout Visualisasi

![A](https://user-images.githubusercontent.com/56098129/79423047-26e67880-7fe8-11ea-957a-65b64ffcd027.PNG)

### Tahapan Visualisasi
Jika format data sudah sesuai maka selanjutnya adalah memvisualkan data menggunakan Google Charts. Pertama, pastikan kode pada file controllers/Visin.php adalah seperti berikut:

![4](https://user-images.githubusercontent.com/56098129/79423063-2a79ff80-7fe8-11ea-9dc6-8554bd1d468b.PNG)
![5](https://user-images.githubusercontent.com/56098129/79423064-2b129600-7fe8-11ea-9452-7f955f283c69.PNG)

Selanjutnya update kode Javascript yang ada pada file view/visin.php menjadi seperti berikut ini:

![6](https://user-images.githubusercontent.com/56098129/79423065-2bab2c80-7fe8-11ea-915b-6e8b7674ef8d.PNG)
![7](https://user-images.githubusercontent.com/56098129/79423066-2bab2c80-7fe8-11ea-965b-728678bbf7bc.PNG)

Maka Hasilnya sebagai Berikut :

![8](https://user-images.githubusercontent.com/56098129/79423068-2c43c300-7fe8-11ea-9ec3-cd6247516798.PNG)

### Data Penjualan Berdasarkan Sales
Proses pengolahan data untuk mengerjakan problem statement ini adalah seperti pada visualisasi sebelumnya. Pada bagian ini akan ditampilkan kode-kode yang berkaitan dengan visualisasi yang dimaksud.

Untuk membuat visualisasi penjualan berdasarkan sales, update file controllers/Visin.php sehigga menjadi seperti berikut:

![9](https://user-images.githubusercontent.com/56098129/79423071-2cdc5980-7fe8-11ea-8db4-c1db38b40fdb.PNG)
![10](https://user-images.githubusercontent.com/56098129/79423072-2d74f000-7fe8-11ea-9371-203dc2070376.PNG)

Update juga file view/visin.php menjadi seperti kode berikut:

![11](https://user-images.githubusercontent.com/56098129/79423074-2d74f000-7fe8-11ea-9122-c9fc04101c0f.PNG)
![12](https://user-images.githubusercontent.com/56098129/79423077-2e0d8680-7fe8-11ea-9e45-8b4ff4fbfeaa.PNG)

Perubahan kode-kode diatas akan menghasilkan tampilan sebagai berikut:

![13](https://user-images.githubusercontent.com/56098129/79423078-2ea61d00-7fe8-11ea-81b3-dc3ae697bc00.PNG)

### Data Penjualan Berdasarkan Produk

Update file controllers/Visin.php

![14](https://user-images.githubusercontent.com/56098129/79423080-2f3eb380-7fe8-11ea-86b3-0b503cc44c20.PNG)
![15](https://user-images.githubusercontent.com/56098129/79423082-2f3eb380-7fe8-11ea-8cef-8dec2df5bfd2.PNG)

Update file views/visin.php

![16](https://user-images.githubusercontent.com/56098129/79423084-2fd74a00-7fe8-11ea-89e3-2fec4c6621c9.PNG)
![17](https://user-images.githubusercontent.com/56098129/79423086-306fe080-7fe8-11ea-8a46-e3b92e6cc737.PNG)

Tampilan hasilnya sebagai berikut

![18](https://user-images.githubusercontent.com/56098129/79423089-31087700-7fe8-11ea-91eb-b13df597e0af.PNG)

### Data Penjualan Berdasarkan Bulan di Tahun Tertentu
Update file controllers/Visin.php:

![19](https://user-images.githubusercontent.com/56098129/79423091-31087700-7fe8-11ea-8219-15fcd915d250.PNG)
![20](https://user-images.githubusercontent.com/56098129/79423092-31a10d80-7fe8-11ea-8c7c-8a3f0171511b.PNG)
![21](https://user-images.githubusercontent.com/56098129/79423094-3239a400-7fe8-11ea-91d8-c5db02c3fc74.PNG)

Selanjutnya, update juga file views/visin.php:

![22](https://user-images.githubusercontent.com/56098129/79423096-32d23a80-7fe8-11ea-8ffd-d56773584fb7.PNG)
![23](https://user-images.githubusercontent.com/56098129/79423098-32d23a80-7fe8-11ea-8f48-ba9916bb4233.PNG)

Tampilan yang dihasilkan dari program diatas adalah:

![24](https://user-images.githubusercontent.com/56098129/79423099-336ad100-7fe8-11ea-9d7e-64c2a916c5f3.PNG)

# Membuat Problem Statement Tambahan

1. Bagaimana Data Produk Terjual Berdasarkan Region
2. Bagaimana Total Penjualan berdasarkan bulan di tahun tertentu

## Visualisasi

### Data Terjual Berdasarkan Region
* Update file controllers/Visin.php, untuk membuat fungsinya:

![1](https://user-images.githubusercontent.com/56098129/79429869-4edad980-7ff2-11ea-9dc0-29ec44293949.PNG)

* Selanjutnya,Lakukan pemanggilan fungsi di function index()

![2](https://user-images.githubusercontent.com/56098129/79429872-4edad980-7ff2-11ea-91cb-937b253d5b96.PNG)

* Melakukan penambahan file controller/view.php, untuk menampilkan Chart yang di inginkan:

![3](https://user-images.githubusercontent.com/56098129/79429842-497d8f00-7ff2-11ea-8c29-c2d14e9ae936.PNG)
![4](https://user-images.githubusercontent.com/56098129/79429848-4aaebc00-7ff2-11ea-9d21-88d9147483b4.PNG)

* Membuat tampilan html pada body dan memanggil id nya

![5](https://user-images.githubusercontent.com/56098129/79429850-4aaebc00-7ff2-11ea-86a2-ff4dcd840e5a.PNG)

* Maka Hasilnya Akan seperti gambar berikut:

![6](https://user-images.githubusercontent.com/56098129/79429852-4b475280-7ff2-11ea-9974-fe4868e3dbff.PNG)

### Total Penjualan Berdasarkan Bulan di Tahun Tertentu

* Update file controllers/Visin.php, untuk membuat fungsinya:

![7](https://user-images.githubusercontent.com/56098129/79429855-4bdfe900-7ff2-11ea-8610-6d8f8cb31a23.PNG)

![8](https://user-images.githubusercontent.com/56098129/79429858-4bdfe900-7ff2-11ea-9dc4-7b50f0c9b0c4.PNG)

* Selanjutnya,Lakukan pemanggilan fungsi di function index()

![9](https://user-images.githubusercontent.com/56098129/79429861-4c787f80-7ff2-11ea-88c1-15cfefd7cab5.PNG)

* Melakukan penambahan file controller/view.php, untuk menampilkan Chart yang di inginkan

![10](https://user-images.githubusercontent.com/56098129/79429863-4da9ac80-7ff2-11ea-9f2f-fc9100b75d3b.PNG)

* Membuat tampilan html pada body dan memanggil id nya

![11](https://user-images.githubusercontent.com/56098129/79429865-4e424300-7ff2-11ea-8bc0-676d531c3fa9.PNG)

* Maka Hasilnya seperti gambar berikut:

![12](https://user-images.githubusercontent.com/56098129/79430971-f278b980-7ff3-11ea-9d94-5f21a3f90450.PNG)