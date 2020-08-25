angkah-langkah pengerjaan : APLIKASI BUKU ALAMAT

Langkah pertama kita harus memastikan sudah menginstal Angular pada node js

Kemudian, klik Windows dengan CTRL+R dan akan muncul Open cmd klik OK

Selanjutnya, ketik perintah ng new buku-alamat untuk menghasilkan folder baru bernama buku-alamat

image

Lalu, perintah ng new buku-alamat tersebut akan menghasilkan output Would you like to add Angular routing? (y/N). Maka ketik y untuk membuat Angular Routing yang berfungsi untuk mengatur navigasi halaman
image

Lalu, akan muncul pertanyaan Which stylesheet format would you like to use?. Pilihlah CSS untuk membuat pengaturan style desain menggunakan CSS
image

Setelah itu, hasil dari Which stylesheet format would you like to use?. Dan memilih CSS maka seperti gambar berikut
image

image

Lalu, arahkan terminal ke folder yang telah dibuat tadi dengan perintah cd buku-alamat
image

Dan, ketikkan perintah ng serve tunggu hingga muncul "compiled successfully"
image

Tanda proses ini berhasil adalah munculnya informasi "Compiled successfully"
image

Setelah itu, buka browser dan arahkan ke alamat localhost:4200. Artinya sistem Angular membuat server portable yang dapat diakses pada alamat domain localhost dengan port 4200
image

Selanjutnya, pastikan terminal sudah mengarah pada folder project Angular yang sebelumnya sudah dibuat. Jika server sebelumnya masih berjalan, tekan Ctrl+C untuk menghentikan server Angular yang berjalan
image

Lalu, ketik ng @angular/material di cmd seperti gambar berikut
image

Setelah itu, pilih indigo/pink dan enter
image

Buka aplikasi sublime
image

Dan open file app.module.ts untuk memasukkan modul komponen Material Desain kedalam modul
image

Buka file app.component.html untuk memasukkan komponen desain pada file tersebut
image

Lalu, buka app.component.css untuk menambahkan css
image

Setelah itu, ketikkan button pada app.module.ts untuk menambahkan komponen button
image

Kemudian, buka app.component.html untuk menambahkan button didalam toolbar
image

Selanjutnya, ke app.module.ts untuk menambahkan card, list, dan icon
image

Lalu, desain card di bagian app.component.html dan masukkan gambar di src/assets jangan lupa sesuaikan alamatnya, dan tambahkan gambar dengan nama avatar.png
image

Tambahkan lagi css pada bagian app.component.css
image

Langkah selanjutnya yaitu membuat list menu dengan menambahkan kode pada app.module.ts dan pada app.component.html, dengan kode yang berbeda
image

image

Kemudian, pada file app.module.ts tambahkan modul MatDialog, MatFormField, dan MatInput
image

Setelah itu, kembali ke cmd untuk menambahkan komponent baru dengan perintah "ng generate" component tambah-alamat dan akan menambahkan komponen baru yang secara otomatis, maka secara otomatis akan menambahkan kode baru pada app.module.ts

Tambahkan komponen pada atribut entryComponents yang ada pada app.module.ts

Setelah itu, buka file tambah-alamat.component.html dan membuat kode html

image

Lalu buka app.componenet.ts untuk menambahkan kode untuk menampilkan dialog
image

Dan, tambahkan perintah "click" pada app.component.html
image

Kemudian, kembali ke cmd dan ketikkan perintah ng generate component detail-alamat

Selanjutnya, buka file detail-alamat.component.html di sublime dan mengetikkan kode html

image

Setelah itu, ke app.module.ts dan tambahkkan detailAlamatComponent pada entryComponenets
image

Lalu, tambahkan tombol detail pada list menu yang ada di app.component.html
image

Kembali ke cmd dan mengetikkan perintah "ng g c dialog-konfirmasi"

Buka file app.module.ts dan pada entryComponent tambahkan atributDialogKonfirmasi, lalu import DialogKonfirmasiComponent pada app.component.ts, dan tambahkan fungsi untuk menampilkan dialog

image

image

Selanjutnya, tambahkan kode HTML pada file dialog-konfirmasi/dialog-konfirmasi.html

Dan pada dialog-konfirmasi.ts tambahkan fungsi konfirmasi()

image

Langkah selanjutnya jalankan apache dan mysql pada xampp, lalu pindahkan file aplikasi yang telah di download pada folder htdocs yang di xampp dan jangan lupa untuk di ekstrak kemudian rename menjadi rest-api
image

Pasang http pada app.module.ts
image

Lalu, ke cmd dan ketikan perintah ng g service api
image

Tuliskan kode dan fungsi pada api.service.ts
image

image

Setelah itu tambahkan kode pada file app.component.ts
image

Untuk mengecek status rest-api ketikkan http://localhost/rest-api/index.php/api/status , jika sudah terhubung maka akan ada output "ok"

Langkah selanjutnya yaitu buka pada browser dengan mengetik alamat localhost/phpmyadmin untuk membuat database dengan nama buku-alamat, lalu membuat table dengan nama table alamat dengan kolom yang berisikan (id, nama, hp, email, alamat, kota, propinsi, dan kode pos)

image

Lalu, ke bagian sql dan ketikkan INSERT INTO alamat (id, nama, hp, email, alamat, kota, propinsi,kodepos) VALUES (NULL, 'Hasanuddin', '0868393826', 'hasanudin@gmail.com', 'Jl. Kenangan No. 66 Umbulharjo', 'Yogyakarta', 'DIY','23456');
image

Setelah itu, buka file database.php di sublime dan pada atribut database isikan dengan buku_alamat
image

Selanjutnya, ubah kode pada api.service.ts, app.component.ts, dan app.component.html, dengan kode yang berbeda

Dan, menambahkan data baru dimulai dengan sesuaikan kode pada api.service.ts, tambah-alamat.component.html dan tambah-alamat.component.ts

Lalu, buka app.module.ts dan tambahkan form

image

Buka file app.component.ts dan sesuaikan kode untuk membuat data secara otomatis diperbarui ketika terdapat pembaharuan
image

Kemudian, pada file app.component.html sesuaiakan trigger pada tombol yang membuka dialog detail, dan buka app.component.ts, detail-alamat.component.ts, dan detail-alamat.componenet.html untuk menyesuaikan kode

Buka file app.component.html dan tambahkan parameter item pada edit alamat, dan item.id pada konfirmasi hapus

image

Selanjutnya, adalah menyesuaikan kode pada app.component.ts dan tambah-alamat component.ts

Setelah itu, membuat fungsi penghapusan data yang pertama perlu memodifikasi kode pada app.component.ts

image

image

Dan berikut adalah hasil dari setiap coding:
APP.MODULE.TS

image

image

APP.COMPONENT.HTML

image

APP.COMPONENT.TS

image

image

APP.COMPONENT.CSS

image

TAMBAH-ALAMAT.COMPONENT.HTML

image

TAMBAH-ALAMAT.COMPONENT.TS

image

DETAIL-ALAMAT.COMPONENT.HTML

image

DETAIL-ALAMAT.COMPONENT.TS

image

DIALOG-KONFIRMASI.COMPONENT.HTML

image

DIALOG-KONFIRMASI.COMPONENT.TS

image

API.SERVICE.TS

image

DATABASE.PHP

image

Berikut adalah Hasil Pengerjaan

image

image

image

image

image

MENDISTRIBUSIKAN APLIKASI KE WEBSITE

Pertama, ke cmd dan ketikkan peritan ng build --base-href ./
image

Selanjutnya, akan terbuat folder dist pada folder buku-alamat tadi

Kemudian, Pindahkan isi folder tersebut pada folder htdocs pada Xampp, dan rename dengan buku-alamat

Lalu, akses melalui browser dengan mengetikkan localhost/buku-alamat

 Add a custom footer
 Pages 2
Find a Page…
Home
Aplikasi Buku Alamat
 Add a custom sidebar
Clone this wiki locally
