# Apa itu redis?
Redis singkatan dari *Remote Dictionary Server* adalah penyimpanan struktur data berbasiskan memory yang open source dan sangat cepat. Redis biasanya digunakan sebagai database, cache, ataupun message broker.  
Halaman utama [Redis](https://redis.io).  

## Key-Value
Redis berbasis *key-value* yang mana data disimpan dalam bentuk pair (*key-value*).  
Key disini mirip seperti primary key ataupun key name dalam suatu json, sedangkan value adalah isi dari datanya.  
Contoh *key-value*:
| Key   | Value     |
|-------|-----------|
| key1  | Ini key 1 |
| angga | Angga Vb  |

## In-Memory Database
Redis menyimpan datanya di memory atau RAM maka dari itu melakukan request ataupun store data bisa sangat cepat menggunakan redis. Kita juga bisa menyimpan data tersebut secara permanent ke disk storage (Hardisk). Namun biasanya data di dalam disk hanya dijadikan backup saja ketika redis di restart. selama redis berjalan (aktif), redis hanya akan melakukan manipulasi data ke memory saja.

## Prinsip Implementasi Redis
Redis biasanya digunakan ketika aplikasi mulai mengalami bottleneck performa, khususnya pada data yang bersifat sementara dan sering berubah seperti keranjang belanja atau session user.

Pada arsitektur tanpa Redis, setiap perubahan keranjang (tambah, hapus, ubah jumlah produk) akan langsung membebani database, padahal sebagian besar keranjang tidak pernah sampai ke tahap checkout.

Dengan Redis, data keranjang disimpan sementara di memory sehingga operasi add/update cart dapat dilakukan dengan cepat dan atomic, sekaligus mengurangi beban write ke database. Redis juga mendukung TTL sehingga abandoned cart dapat terhapus otomatis.

Saat proses checkout, server tetap melakukan validasi ulang ke database untuk memastikan ketersediaan stok dan harga, karena database tetap menjadi sumber kebenaran utama. Redis hanya berperan sebagai penyimpan state sementara sebelum checkout, bukan sebagai penentu transaksi final.

# Menjalankan Redis
Untuk bisa menjalankan redis pada local, kita bisa mengunjungi situs [Redis][https://redis.io/docs/latest/get-started/]. Silahkan install terlebih dahulu dan ikuti tiap langkahnya hingga selesai.
Setelah Redis terinstall akan ada 2 perintah yang bisa digunakan yaitu `redis-server` dan `redis-cli`.

## Redis Serveer
Redis server adalah server dari redis itu sendiri. Jika di ibaratkan komputer maka bentuk fisiknya redis adalah komputer itu sendiri. Atau seperti database lainnya, biasanya jika terbiasa menggunakan CLI kita perlu menghidupkan databasenya terlebih dahulu seperti contoh `sudo systemctl start mysql` untuk database MySQL. Pada redis untuk menjalankan server redis bisa menggunakan perintah `redis-server`.  
<img src="images/redis-server.png" width="500" height="500">

## Redis CLI
Redis CLI adalah command line untuk client yang bisa digunakan untuk interaksi dengan Redis. contoh pada MySQL biasanya menggunakan `mysql -u root -p` untuk masuk ke CLI MySQL, di redis juga sama yaitu menggunakan `redis-cli` yang secara default akan menggunakan ip *localhost* dan port *6379*. Jika setup di localmu berbeda dan ingin menggunakan port yang berbeda juga maka bisa menggunakan perintah berikut:  
`redis-cli -h [host] -p [port]`

# Database
Redis memliki skema yang sama seperti penyimpanan data lainnya yaitu mempunyai database didalamnya. Namun jika di database seperti PostgreSQL ataupun MySQL biasa membuat database menggunakan namanya, di redis menggunakan angka dibanding menggunakan nama. Secara default database yang digunakan di redis adalah 0 dan jumlah awal database yang ada yaitu 16.  
Database bisa di akses dengan menggunakan `select [database]` yang mana parameter `database` diisi dengan nomor database yang ada. Urutan nomor database pada redis yaitu dimulai dari 0 hingga maksimal sesuai konfigurasi awal. Jika masih default maka maksimal nomor database yaitu `15` (0-15 untuk total 16 database).

# Operasi Data String
| Operasi              | Keterangan                                               | Contoh                      | Response                                            |
|----------------------|----------------------------------------------------------|-----------------------------|-----------------------------------------------------|
| set [key] [value]    | mengubah string value dari key (menambah baru juga bisa) | `set name "Angga VB"`       | OK                                                  |
| get [key]            | mendapatkan value menggunakan key                        | `get name`                  | "Angga VB" or (nil)                                 |
| exists [key]         | mengecek apakah key memiliki value                       | `exists name`               | (integer) 1 [true] or (integer) 0 [false]           |
| del key [key]        | menghapus berdasarkan key                                | `del key [name]`            | (integer) 1 [true] or (integer) 0 [false]           |
| append [key] [value] | menambahkan value tambahan ke key                        | `append name " Redis"`      | (integer) 6 [panjang penambahan] ["Angga VB Redis"] |
| keys [pattern]       | mencari key menggunakan patterns                         | `keys *` [* untuk wildcard] | 1) "test" 2) "test2" 3) "test3"                     |
  

# Operasi Multiple Data String
| Operasi                       | Keterangan                                                 | Contoh                                     | Response                        |
|-------------------------------|------------------------------------------------------------|--------------------------------------------|---------------------------------|
| mget key [key]                | mendapatkan semua value dari semua key yang dimasukkan     | `mget key test test1 test2`                | 1) "Angga VB" 2) "200" 3) "300" |
| mset key value [key value...] | mengubah atau menambahkan multiple keys ke multiple values | `mset test1 "200" test2 "300" test3 "100"` | OK                              |

# Operasi Expiration Data String
Secara default ketika menyimpan data di redis maka akan disimpan secara permanen hingga suatu saat kita sendiri menghapusnya. Terkadang ada kasus tertentu yang membutuhkan penyimpanan *temporary* yang ingin dihapus dalam kurun waktu tertentu. Contoh nyatanya ada pada penyimpanan token user dalam jangka waktu tertentu, jika user tersebut tidak aktif dalam jangka waktu tersebut maka token akan otomatis terhapus.  
| Operasi                       | Keterangan                                                                    | Contoh                                       | Response                                                                                              |
|-------------------------------|-------------------------------------------------------------------------------|----------------------------------------------|-------------------------------------------------------------------------------------------------------|
| expire [key] [seconds]        | menambahkan time atau waktu kedalam key yang sudah ada (dalam hitungan detik) | `expire test 5` [5 detik akan hilang]        | (integer) 1 [true atau sukses]                                                                        |
| setex [key] [seconds] [value] | menambahkan atau membuat baru beserta limit waktunya                          | `setex angga 10 "Angga 5 detik akan hilang"` | OK                                                                                                    |
| ttl [key]                     | melihat sisa waktu (dalam hitungan detik) dari sebuah key                     | `ttl angga`                                  | (integer) 3 [3 detik lagi] (integer) -1 [tidak ada expire] (integer) -2 [sudah expire atau tidak ada] |
# Operasi Increment & Decrement
| Operasi                   | Keterangan                                            | Contoh                              | Response                                                                                                            |
|---------------------------|-------------------------------------------------------|-------------------------------------|---------------------------------------------------------------------------------------------------------------------|
| incr [key]                | plus 1 value pada key tersebut [wajib integer]        | `incr counter` `incr test3`         | (integer) 1 [key tidak ada maka dibuat baru dengan integer 1] (integer) 101 [key sudah ada maka increment langsung] |
| decr [key]                | minus 1 value pada key tersebut [wajib integer]       | `decr counter` `decr test3`         | (integer) 0 (integer) 100                                                                                           |
| incrby [key] [increments] | menjumlah langsung nilai increment pada key tersebut  | `incrby counter 5` `incrby test3 5` | (integer) 5 (integer) 105                                                                                           |
| decrby [key] [increments] | mengurangi langsung nilai decriment pada key tersebut | `decrby counter 5` `decrby test3 5` | (integer) 0 (integer) 100                                                                                           |

# Operasi Flush
| Operasi  | Keterangan                                | Contoh     | Response |
|----------|-------------------------------------------|------------|----------|
| flushdb  | menghapus semua data di database tersebut | `flushdb`  | OK       |
| flushall | menghapus semua data di semua database    | `flushall` | OK       |

# Pipeline
Redis `pipeline` adalah suatu perintah yang dikirim dari client ke server melalui Request/Response Protocol yang mana tiap request yang dikirim ke server redis akan diterima dan di response langsung oleh redis.  
Perintah `pipeline` ini sangat berguna ketika ada pengiriman data dalam jumlah besar, contohnya ada migrasi dari suatu database ke redis.  
Dengan menggunakan `pipeline`, redis bisa melakukan penginputan data banyak sekaligus dalam satu request atau perintah.

Untuk mengoperasikannya bisa menggunakan perintah berikut:  
`redis-cli -h [host] -p [port] -n [database] --pipe < [nama-file.txt]`

# Transaction
Pada database relasional, transaction digunakan untuk memastikan serangkaian perintah dieksekusi secara atomic dan konsisten. Jika salah satu perintah gagal, seluruh proses dapat dibatalkan (rollback), dan jika berhasil akan dikunci dengan (commit).  

Redis juga menyediakan mekanisme yang disebut transaction, menggunakan perintah:
- `MULTI` → memulai transaction context
- `EXEC` → mengeksekusi seluruh perintah yang telah di-queue
- `DISCARD` → membatalkan seluruh perintah yang telah di-queue

Namun, transaction di Redis berbeda secara konsep dengan transaction pada database relasional. Redis tidak menyediakan rollback maupun isolasi data. Saat `MULTI` dijalankan, Redis hanya mengantrekan perintah ke dalam queue dan tidak langsung mengeksekusinya. Seluruh perintah baru akan dieksekusi saat `EXEC` dipanggil.  

Redis transaction lebih tepat dipahami sebagai atomic execution of queued commands atau mungkin bahasa lainnya seperti pembungkusan serangkaian proses yang nantinya akan di jalankan `EXEC` atau dibatalkan `DISCARD`, bukan sebagai mekanisme konsistensi data seperti pada RDBMS. Jika terjadi error pada salah satu perintah saat `EXEC`, perintah lain tetap dijalankan dan tidak ada rollback otomatis.  
<image src="images/transaction.png" width="300">

# Server Config & Information
## Configuration
Untuk mengelola configurasi dapat membuat sebuah file bernama `redis.conf` lalu masukkan konfigurasinya.  
Berikut konfigurasi default dari halaman resminya: [redis.conf - ver8.4](https://github.com/redis/redis/blob/8.4/redis.conf).  

### [Protected Mode](#protected-mode)
Protected Mode adalah satu fitur keamanan untuk membatasi akses redis. Secara default fitur ini sudah aktif, namun karena parameter `bind` pada `redis.conf` tidak ada atau belum di masukkan maka aksesnya dibatasi hanya ke *localhost* atau *12.0.0.1* saja.

### Bind
Ini berkaitan dengan bahasan sebelumnya pada [Protected Mode](#protected-mode), `bind` digunakan untuk mengekspos (*expose*) atau mengatur IP redis menggunakan IP yang dapat digunakan.  
<image src="images/ip-bind.png" width="300" />  
Setelah ini `redis-server` perlu di *restart* terlebih dahulu.  
Jadi setelah ini untuk masuk ke `redis-cli` menggunakan perintah `redis-cli -h 192.168.1.9 -p 6379 -n 0`

### Security
Setelah IP sudah di expose dengan menambahkan `bind` pada `redis.conf`, maka ketika kita mengakses dan mencoba untuk mengoperasikan redis maka akan muncul error.  
<image src="images/error-security.png" width="700" />  
Hal ini terjadi karena kita mengakses redis tanpa melalui *Authentication* terlebih dahulu.

#### Authentication
`Authentication` adalah proses verifikasi identitas atau user untuk memastikan bahwa *credentials* yang mengakses adalah identitas yang benar.

#### Authorization
`Authorization` adalah proses memberikan hak akses kepada user atau identitas yang punya *credentials* dan berhasil melakukan *Authentication*.  
Untuk detail penambahan `Authorization` bisa melihat halaman berikut [ACL Rules](https://redis.io/docs/latest/operate/oss_and_stack/management/security/acl/).  

Berikut contoh penambahan auth pada `redis.conf`:  
<image src="images/authorization.png" width="350" />  
Untuk user `default` memiliki authorization hanya bisa terkoneksi saja, jadi ketika pertama kali masuk ke `redis-cli`, user pertama kali masuk adalah user `default`.  
Untuk user `angga` memiliki izin `+@all` yang artinya bisa menjalankan semua perintah termaksud perintah admin. Lalu `~*` adalah memberikan semua akses key seperti `GET`, `SET`, dan `DEL`. Dan yang terakhir `>angga12345` adalah password dari user angga.  
<image src="images/auth-success.png" width="500" />

## Monitor
Di redis terdapat juga fitur monitor untuk memantau setiap query atau operasi apa saja yang dijalankan. Untuk melakukan monitor dapat menjalankan perintah `monitor` pada redis-cli.  

## Server Information
Terdapat beberapa command cli tambahan untuk mendapatkan informasi server yaitu:  
- `info` → mendapatkan semua informasi dan statistik terkait server redis.  
- `config get [key]` → mendapatkan value dari parameter yang ada pada file `redis.conf`.
- `client list` → menampilkan informasi semua client yang sedang aktif mengakses cli.
- `client id` → mendapatkan client ID dari koneksi anda saat ini.
- `client kill [ip:port]` → mematikan client berdasarkan ip dan port nya (cara ini agak kurang efektif karena user akan otomatis login ulang).