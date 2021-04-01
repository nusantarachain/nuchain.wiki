
## Bagaimana cara menjadi validator?

Baca: [cara menjadi validator](https://github.com/nusantarachain/nuchain/wiki/Menjadi-Validator)

## Kenapa validator saya berada di waiting list terus?

Ini berkaitan dengan maksimal validator pada Nuchain yang bisa dilihat di bagian **Staking** > **Staking overview**

![maksimal validator](https://i.imgur.com/8snPCSR.png)

Apabila jumlah validator telah mencapai batas maksimal maka sistem akan melakukan mekanisme pemilihan untuk menentukan siapa yang layak untuk masuk ke jajaran validator yang mana kelayakannya ditentukan oleh beberapa hal:
1. Ketersediaan mesin validator yang selalu aktif/online. Jadi kalau mesin posisi mati atau sering mati maka akan jarang terpilih.
2. Jumlah *stake* yang dijaminkan, semakin tinggi jumlah *stake* yang dijaminkan semakin tinggi kemungkinan terpilih sebagai validator.

## Berapa stake minimal untuk bisa selalu terpilih sebagai validator?

Tidak ada jumlah stake minimal, tetapi apabila batas maksimal jumlah validator telah tercapai validator yang tidak masuk butuh *stake* lebih besar dari *stake* validator terkecil saat ini untuk bisa menggantikannya, untuk melihat berapa nilai *stake* terkecil pada validator saat ini bisa lihat bagian **Staking** > **Targets**:

![Minimal rata-rata stake nuchain](https://i.imgur.com/OTA9AfB.png)

## Kapan validator dipilih?

Validator dipilih oleh sistem setiap akhir sesi (4 jam sekali).

## Saya telah menjadi validator tapi setelah sekian hari tidak mendapatkan *rewards*?

Ada beberapa kemungkinan:
1. **Belum terpilih** - pastikan validator Anda telah masuk ke daftar validator aktif, bisa lihat [di dashboard bagian staking](https://dashboard.nuchain.network/#/staking). Apabila belum kemungkinan validator Anda berada di bagian *waiting* yang artinya belum terpilih oleh sistem.
2. **Belum di-payout** - validator mendapatkan *rewards* di setiap akhir era, dimana user perlu melakukan *payout* untuk mencairkan ARA-nya. Cara *payout* bisa baca [di sini](https://github.com/nusantarachain/nuchain/wiki/Payout).
3. **Mesin mati** - mesin yang digunakan untuk validator mati atau tidak aktif sehingga tidak membuat blok sama sekali.
4. **Belum dihubungkan** - mesin validator belum dihubungkan menggunakan *session key*, baca [cara menjadi validator](https://github.com/nusantarachain/nuchain/wiki/Menjadi-Validator) untuk melihat cara menghubungkannya.

## Apakah Nuchain mendukung Smart Contract?

Ya, Nuchain mendukung Smart Contract, contoh aplikasi Smart Contract-nya bisa lihat [di sini](https://github.com/nusantarachain/onchain-apps).

## Apakah ada program Faucet?

Ya, ada dari komunitas: [https://faucet.nuchain.id](https://faucet.nuchain.id/).

## Apa itu Era

Era adalah putaran waktu yang di dalamnya terdiri dari beberapa sesi, pada Nuchain 1 era setara dengan 24 jam. Era ini memudahkan sistem dalam menghitung *rewards* dan melakukan perubahan yang terjadwal.

## Ketika saya menjadi validator aktif dan komputer validator saya mati, apakah ada efeknya?

Ya ada, apabila komputer yang dijadikan validator mati atau membuat *malicious block* ada kemungkinan sistem akan menghukum dengan cara memotong (slashing) **stake** yang Anda jaminkan (**bond**). Adapun besaran nilai yang dipotong dinamis tergantung seberapa membahayakan sebuah aktifitas tersebut pada jaringan.

## Apa yang dimaksud `sync` ketika menjalankan node pertama kali

Ketika menjalankan *nuchain node* untuk pertama kali maka *node* akan melakukan proses singkronisasi untuk mendapatkan seluruh data blok di jaringan, proses ini akan memakan waktu yang lumayan lama ketika blok sudah sangat banyak, untuk mempercepat proses singkronisasi Anda bisa download *presync* data berikut: 
* [Nuchain Data 1 April 2021 full RocksDB](http://dmcd6hvaqrxz0.cloudfront.net/nuchain/presync-data/nuchain-snapshot-20210401-full-rocks.7z)

Extract menggunakan [7zip](https://www.7-zip.org/) dan arahkan *Nuchain node* ke data tersebut menggunakan parameter `--base-path`.


