## Selamat datang di Panduan Instalasi OpenSID dgn Script-Instller

### Apa itu Installer OpenSID ???
**Installer OpenSID** adalah script yg digunakan untuk melakukan proses pemasangan website secara mudah dengan melalui tahapan-tahapan yang diajurkan oleh OpenSID. Instller ini hadir untuk memudahkan pengguna pada saat pemasangan aplikasi OpenSID.

### Apa yang Dibutuhkan ???
* Server 
  * Apache, Nginx, dll
  * Php 7.x.x
  * Minimal MySQL 5.6.5 (2012-04-10, Milestone 8); diperlukan untuk memungkinkan adanya beberapa kolom berisi TIMESTAMP pada suatu tabel.

    > Untuk pengguna linux, install: php-gd

* OpenSID (https://github.com/OpenSID/OpenSID/releases)
* Installer (https://github.com/OpenSID/releases)
* Database (jika ingin menggunakan database lain)

### Bagaimana Proses Instalasi ???
Pada tutorial ini saya menggunakan laragon pada windows 10.
1. Jalankan Server.
2. Extract OpenSID [1] dan OpenSID-Intaller [2] pada folder (Jika muncul peringatan timpa file, silahkan setujui):
   > localhost : folder project (../htdoc/nama_project)

   > hosting : public_html / wwww
3. Buat database baru.

![](https://user-images.githubusercontent.com/57283157/80909287-2f151680-8d51-11ea-9148-02bc23420d95.png)

4. Buka website anda (contoh http://manurung.desa.id/).

![](https://user-images.githubusercontent.com/57283157/80909272-26244500-8d51-11ea-9f77-018ade7b2ab3.png)

5. Klik tombol **Mulai**, maka anda akan dialihkan ke halaman pengaturan basisdata. Input data ke dalam form tsb sesuai dengan settingan yang anda miliki.

![](https://user-images.githubusercontent.com/57283157/80909276-291f3580-8d51-11ea-864a-833600771d17.png)

6. Jika settingan anda tdk sesuai / Langkah [3] belum dilakukan, maka akan muncul pesan gagal koneksi.

![](https://user-images.githubusercontent.com/57283157/80909273-28869f00-8d51-11ea-96af-c7d48a6832ca.png)

7. Tekan tombol **Coba Lagi** untuk kembali ke Langkah [5]. Jika settingan sudah sesuai, maka anda akan dialihkan ke halaman impor basisdata.

![](https://user-images.githubusercontent.com/57283157/80909278-29b7cc00-8d51-11ea-8f66-cf2a64ed64c5.png)

8. Pada halaman impor basis data terpat pilihan mengosongkan / tdk mengosongkan basisdata. Jika anda memilih mengosongkan, maka dataawal yg disediakan akan dihapus pd saat proses import. (Data yg dihapus tdk termasuk data system). 

![](https://user-images.githubusercontent.com/57283157/80909278-29b7cc00-8d51-11ea-8f66-cf2a64ed64c5.png)

9. Tekan tombol **Import** maka proses impor akan dijalankan. Proses ini akan memakan waktu beberapa menit tergantung ukuran basisdata dan hosting yg anda gunakan.

10. 