## Selamat datang di Panduan Instalasi OpenSID

### Apa itu Installer OpenSID ???
**Installer OpenSID** adalah script yg digunakan untuk melakukan proses pemasangan website secara mudah dengan melalui tahapan-tahapan yang dianjurkan oleh OpenSID. Instller ini hadir untuk memudahkan pengguna pada saat pemasangan aplikasi OpenSID.

### Apa yang Dibutuhkan ???
* Server 
  * Apache, Nginx, dll
  * Php 7.x.x
  * Minimal MySQL 5.6.5 (2012-04-10, Milestone 8); diperlukan untuk memungkinkan adanya beberapa kolom berisi TIMESTAMP pada suatu tabel.

    > Untuk pengguna linux, install: php-gd

* OpenSID (https://github.com/OpenSID/OpenSID/releases)
* Installer (https://github.com/OpenSID/installer/releases)
* Contoh Data Awal(jika ingin menggunakan database lain)

### Bagaimana Proses Instalasi ???
1. **Jalankan Server**.
2. **Extract File**. Extract OpenSID [1] dan OpenSID-Intaller [2] pada folder (Jika muncul peringatan timpa file, silahkan setujui):
   > localhost : folder project (../htdoc/nama_project)

   > hosting : public_html / wwww

3. **Buat database baru**.

    ![](https://user-images.githubusercontent.com/57283157/80909287-2f151680-8d51-11ea-9148-02bc23420d95.png)

4. Halaman **Selamat Datang**. Buka website anda (contoh http://manurung.desa.id/). Tekan **Mulai**.

    ![](https://user-images.githubusercontent.com/57283157/80909272-26244500-8d51-11ea-9f77-018ade7b2ab3.png)

5. Halaman **Pengaturan Basisdata**. Isikan nama basisdata, pengguna, sandi dan host pd halaman tsb sesuai dengan settingan yang sudah anda buat sebelumnya. Tekan **Hubungkan**.

    ![](https://user-images.githubusercontent.com/57283157/80909276-291f3580-8d51-11ea-864a-833600771d17.png)

6. Halaman **Gagal Koneksi Basisdata**. Jika settingan anda tdk sesuai / Langkah [3] belum dilakukan, maka akan muncul pesan gagal koneksi. Tekan **Coba Lagi** untuk kembali ke Langkah [5].

    ![](https://user-images.githubusercontent.com/57283157/80909273-28869f00-8d51-11ea-96af-c7d48a6832ca.png)

7. Halaman **Impor Basisdata**. Terpat pilihan mengosongkan / tdk mengosongkan basisdata. Jika anda memilih mengosongkan, maka dataawal yg disediakan akan dihapus pd saat proses import. (Data yg dihapus tdk termasuk data system).

    ![](https://user-images.githubusercontent.com/57283157/80909278-29b7cc00-8d51-11ea-8f66-cf2a64ed64c5.png)

   Tekan **Import** maka proses impor akan dijalankan. Proses ini akan memakan waktu beberapa menit tergantung ukuran basisdata dan hosting yg anda gunakan. Setelah proses impor selesai, maka anda akan arahkan ke halaman pengaturan profil desa.

8. Halaman **Pengaturan Profil Desa**. Isikan data yg dibutuhkan sesuai dengan data desa anda. Tekan **Lanjutkan**.

    ![](https://user-images.githubusercontent.com/57283157/80909279-2a506280-8d51-11ea-9db7-dfc6c13e1612.png)

9. Halaman **Pengaturan Pengguna**. Input username dan password (min. 5 karakter) yg akan digunakan untuk login nantinya, kemudian tekan **Selesai**.

    ![](https://user-images.githubusercontent.com/57283157/80909282-2b818f80-8d51-11ea-9a08-255ba3f7b8f2.png)

10. Setelah proses instalasi selesai, anda akan diarahkanke halaman migrasi database namun harus melewati halaman login/siteman terlebih dahulu.

11. Setelah proses migrasi selesai, maka website sudah siap digunakan.

