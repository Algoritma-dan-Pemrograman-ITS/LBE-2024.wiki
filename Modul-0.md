# Modul 0 Prerequisite Laravel

Pada modul ini, akan belajar mengenai apa saja yang diperlukan sebelum dapat menjalankan Laravel di laptop anda.

## Daftar Isi

1. [Instalasi XAMPP](#instalasi-xampp)
2. [Instalasi Laragon](#instalasi-laragon)
3. [Instalasi Composer](#instalasi-composer)
4. [Instalasi Laravel](#instalasi-laravel)

## Pendahuluan

Laravel merupakan salah satu kerangka kerja berbasis (framework) PHP yang cukup terkenal dan sering digunakan. Untuk dapat menggunakan Laravel diperlukan beberapa syarat agar dapat berjalan di device kita.

Berikut Merupakan beberapa tool yang diperlukan untuk menjalankan Laravel:

- PHP Version minimal `8.2` atau lebih
- Database Server (MySQL, PostgreSQL dan lainnya)
- Composer

Untuk tambahan perlu install beberapa tools seperti:

- Database Client (PhpMyAdmin,HeidiSQL dan lainnya)
- Code Editor (Visual Studio Code, PHPStorm, dan lainnya)

## Instalasi XAMPP

XAMPP merupakan salah satu software yang dapat digunakan untuk menjalankan PHP dan MySQL di device kita jika anda ingin menginstall Laragon maka baca [disini](#instalasi-laragon).
Akses halaman download XAMPP pada link [berikut](https://www.apachefriends.org/download.html)
![xampp](https://github.com/prnndk/hgts/blob/main/Modul0/source/xampp.png)
Pilih download pada versi `8.2.12` tunggu hingga proses download dimulai. Lakukan instalasi seperti biasa hingga proses selesai.

Buka terminal anda (cmd atau powershell), ketikkan perintah  `SET PATH=%PATH%;C:\xampp\php`
>setelah titik koma merupakan lokasi instalasi xampp anda, ubah jika berbeda dengan folder default installation

Setelah selesai melakukan proses instalasi, buka terminal di windows ketikkan `php -v` jika berhasil maka akan muncul php version yang telah diinstall.

## Instalasi Laragon
Laragon merupakan aplikasi yang lengkap untuk membantu pengembangan web sama seperti dengan XAMPP, namun laragon mempunyai kelebihan untuk lebih mudah di kustomisasi (jika anda sudah melakukan instalasi XAMPP maka tidak perlu untuk menginstal Laragon. 

![Screenshot 2024-09-06 091836](https://github.com/user-attachments/assets/d46d44bd-cb61-4b6e-aef1-9a2b77728f4c)

Buka laman instalasi laragon [disini](https://laragon.org/download/). Pilih Download Laragon - Full dan lanjutkan proses instalasi seperti biasa hingga selesai terinstall di pc anda.

### Menambahkan PHP Version
Karena default version PHP di Laragon merupakan `8.1` dan kebutuhan Laravel untuk menggunakan PHP version `8.2` maka perlu untuk menambahkan versi lain dari PHP.
1. Download PHP Version
Buka halaman untuk install php [disini](https://www.php.net/downloads.php). Silahkan pilih PHP version `>= 8.2` agar memenuhi kebutuhan laravel, pilihlah link untuk windows installation dan pilih untuk mengistall Zip file.
2. Extract file zip
Extract file zip yang telah didownload dan pindahkan hasil ekstraksi ke folder laragon, misalkan anda melakukan instalasi di folder `C:\Laragon` maka pindahkan folder hasil ekstrak ke `C:\Laragon\bin\php`
 
![Screenshot 2024-09-06 093946](https://github.com/user-attachments/assets/07c9a2a1-0228-477f-b830-c02ad4eb921a)

3. Aktifkan versi terbaru PHP
Sekarang buka aplikasi laragon anda dan cek pada menubar anda sebelah pojok kanan
 
![Screenshot 2024-09-06 094218](https://github.com/user-attachments/assets/7e645245-6e05-4204-a8a6-df0d84114614)

Klik kanan pada ikon laragon yang berwarna hijau

![Screenshot 2024-09-06 094322](https://github.com/user-attachments/assets/19770213-6642-4a16-b5bd-5b1c20751f60)

Pilih pada bagian PHP dan pada bagian version pilih version PHP yang telah anda install sebelumnya. Setelah itu jika anda lakukan perintah `php -v` pada terminal maka seharusnya php version anda masih pada `8.1`. Untuk merubah PHP version ke versi yang terbaru anda perlu untuk merubah environment variables pada pc anda. Search environment variable pada search bar pc anda

![search-environment-variable](https://github.com/user-attachments/assets/866cb6b8-1369-418a-acad-2b943c9b075e)

Klik pada tombol `Environment Variables` lalu pada system variables (bagian yang bawah) pilih path dan cari yang mengandung kata `php-8.1` lalu rubah ke path dari folder php yang ada pada folder bin di laragon installation path

![Screenshot 2024-09-06 095242](https://github.com/user-attachments/assets/126d2219-b08d-4d6a-8fd3-004ca0527ff9)

Sekarang coba untuk menjalankan perintah `php -v` di terminal anda.

## Instalasi Composer
Composer merupakan packet dependency manager untuk PHP, dimana dengan menggunakan composer anda dapat dengan mudah menambahkan plugin ataupun packet untuk php. Akses halaman download composer pada link [ini](https://getcomposer.org/download/)

![halaman composer](https://github.com/prnndk/hgts/blob/main/Modul0/source/composer.png)

Klik link `Composer-Setup.exe` pada halaman tersebut didalam bagian windows installer, tunggu proses download hingga selesai.

Jalankan (run) Composer installation wizard. Abaikan jika Anda diminta untuk mengaktifkan mode developer. Lanjutkan proses install. Selanjutnya akan muncul jendela yang meminta Anda untuk mencari baris perintah PHP, namun dapat langsung kita next saja karena composer akan otomatis mencari php yang telah kita install. Klik next hingga muncul tombol install, klik tombol install dan tunggu hingga instalasi selesai. Setelah itu buka terminal anda dan coba ketikkan `composer -v` maka akan muncul seperti dibawah ini.

![terminal composer](https://github.com/prnndk/hgts/blob/main/Modul0/source/composer-terminal.png)

Jika gagal tutup dan buka kembali terminal anda, namun jika masih belum bisa lakukan restart pada device anda.

## Instalasi Laravel

Silahkan buka halaman dokumentasi laravel pada link [berikut](https://laravel.com/docs/11.x#creating-a-laravel-project)

Buka terminal anda dan arahkan pada directory yang diinginkan (anda dapat menggunakan perintah `cd` untuk merubah directory)

Ketikkan `composer create-project laravel/laravel <nama_folder_yang_diinginkan>`
>nama_folder_yang_diinginkan adalah nama folder yang akan dibuat oleh laravel, contoh `composer create-project laravel/laravel myproject` maka akan membuat folder myproject yang berisi file dan folder laravel.

Selanjutnya coba untuk membuka directory yang tadi dibuat dengan perintah `cd`. Lalu coba ketikkan di terminal `php artisan serve` jika proses berhasil maka di terminal akan tampil seperti berikut.
![terminal laravel](https://github.com/prnndk/hgts/blob/main/Modul0/source/artisan.png)

Maka sudah selesai, anda berhasil membuat sebuah project laravel!