Hari ini kita akan mencoba membuat sebuah website blog
* melakukan CRUD pada postingan
* terdapat beberapa kategori, contoh blog tentang programming dengan kategori: web development, game development, competitive programming, cyber security
* relasi 1:N pada post dengan category

## Membuat Proyek
* 

## Connect Database sqlite
1. Pastikan terdapat file <code>database/database.sqlite</code>
2. Lakukan konfigurasi pada <code>.env</code> jika menggunakan .sqlite
```php
DB_CONNECTION=sqlite
# DB_HOST=127.0.0.1
# DB_PORT=3306
# DB_DATABASE=laravel
# DB_USERNAME=root
# DB_PASSWORD=
```
## Migration
Migration merupakan salah satu fitur Laravel yang berfungsi seperti `version control` untuk database. Migration merupakan suatu metode yang bisa digunakan untuk membuat skema database kita secara langsung dengan mengeksekusi kode program, bukan melalui eksekusi query SQL. Dengan menggunakan migration, kita menggantikan query SQL dengan kode program PHP untuk membuat skema database kita.

## Eloquent ORM

# CRUD
Dalam pemrograman komputer, Create, Read, Update, dan Delete (CRUD) adalah empat operasi dasar penyimpanan persisten. CRUD juga terkadang digunakan untuk mendeskripsikan konvensi interface pengguna yang memfasilitasi tampilan, pencarian, dan perubahan informasi menggunakan formulir dan laporan berbasis komputer.

CRUD adalah empat fungsi dasar yang seharusnya dapat dilakukan oleh sebuah model.

## Create
Dapat juga diartikan sebagai fungsi menulis (Write). Dengan kata lain, penambahan data ke dalam database ditampung dalam fungsi ini, sehingga fungsi ini biasa menggunakan method POST.

## Fungsi Create
Biasanya digunakan untuk menampilkan form yang diisi untuk memasukkan data.

1. Tulis kode pada fungsi create()