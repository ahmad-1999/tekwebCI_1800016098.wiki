CodeIgniter merupakan aplikasi sumber terbuka yang berupa kerangka kerja PHP dengan model MVC (Model, View, Controller) untuk membangun situs web dinamis dengan menggunakan PHP. CodeIgniter memudahkan pengembang web untuk membuat aplikasi web dengan cepat dan mudah dibandingkan dengan membuatnya dari awal. CodeIgniter dirilis pertama kali pada 28 Februari 2006. Versi stabil terakhir adalah versi 3.1.11.

    Langkah - langkah pembuatan Form Login dengan franework CI antara lain sebagai berikut :

1. Install CodeIgniter versi 4, download file nya di https://codeigniter.com/ kemudian klik download.

2. Ekstrak file yang sudah di download dalam folder xampp dan masukan ke dalam htdocs dan ubah nama nya menjadi login. ![1](https://user-images.githubusercontent.com/62317026/86690319-04398e00-c032-11ea-93e2-7a6ed2e95aed.png)

3. Untuk melihat apakah sudah terinstal atau belum menggunakan cmd dengan perintah seperti berikut : ![1](https://user-images.githubusercontent.com/62317026/86691850-6c3ca400-c033-11ea-86ac-84170ab66949.png)      
Maka hasilnya seperti ini dengan url http://localhost:8080 ![image](https://user-images.githubusercontent.com/62317026/86692260-cd647780-c033-11ea-92f4-7a98b9df99b6.png)

4. Siapkan tamplate Login dan Fortopolio ![image](https://user-images.githubusercontent.com/62317026/86693747-254fae00-c035-11ea-9839-ee05d9978720.png) ![1](https://user-images.githubusercontent.com/62317026/86694273-a444e680-c035-11ea-8a08-4ff9af242de7.png)

5. Simpan tamplate tersebut ke dalam folder login\public yang ada di dalam htdocs. Dengan membuat folder baru template untuk template login dan tamplate2 untuk dasbos atau halaman lougot. ![1](https://user-images.githubusercontent.com/62317026/86699958-e0c71100-c03a-11ea-9b87-e1a8625d0696.png)

6. Mebuat database seperti di bawah ini : ![1](https://user-images.githubusercontent.com/62317026/86702547-43b9a780-c03d-11ea-8742-f84b103cc3e1.png) 

7. Memasang beberapa komponen CI kedalam form login dengan langkah berikut ini:

     * Melakukan koneksi ke database  dengan membuka folder config dan pilih **Database.php** dan kon figurasikan sesuai dibawah ini dan untuk dasabase disesuaikan dengan nama database yang sudag dibuat : ![image](https://user-images.githubusercontent.com/62317026/86705435-14f10080-c040-11ea-9bbe-e91577c44866.png)

     * Pada bagian folder models buat file baru M_user dan berikan kode seperti dibawah ini untuk melakukan pemanggilan data pada database : ![image](https://user-images.githubusercontent.com/62317026/86705635-4964bc80-c040-11ea-809d-63440f0e8024.png)

     * Buka folder public dan cari form index form login yang ada di dalam folder template dan copy kode nya dan masukan ke dalam folder views dalam file **user_form.php** seperti dibawah ini : ![image](https://user-images.githubusercontent.com/62317026/86773473-e430bb80-c07f-11ea-9cc3-29002a750e6b.png)
Kemudian pada bagian pemanggilan css, js, dll tambahkan perintah <?= base_url('template');?>/ , selanjutnya tambah kan action="<?= base_url('login/login_action'); ?>" pada form untuk mengelola data yang akan di inputkan.

     * Buat file Login.php pada folder Controllers dan tulisan kode dibawah ini : ![image](https://user-images.githubusercontent.com/62317026/86775544-aaf94b00-c081-11ea-883e-f1717cbbf6dc.png)
Pada functions index untuk menampilkan form logim pada views. Untuk login_action melakukan pembacaan input username dan password apakah terdaftar di data base atau belum. jika sudah makan akan masuk ke halaman user jika belum akan tetap berada dalam form login. dan untuk function lougot untuk keluar dari halaman.

     * Buat file **user_dasbor.php** dalam folder views kemudian copi paste seperti form login Kemudian pada bagian pemanggilan css, js, dll tambahkan perintah <?= base_url('tamplate2');?>/  : ![image](https://user-images.githubusercontent.com/62317026/86777215-0b3cbc80-c083-11ea-8e17-987ea887af41.png)
Selanjutnya bagian href="<?= base_url('login/logout'); ?>" untuk melalukan lougot dan ganti nama download yang sebelumnya menjadi lougot.

     * Buat file User.php pada folder Controllers dan tulisan kode dibawah ini untuk menampilkan dasbor Fortopolio : ![image](https://user-images.githubusercontent.com/62317026/86779478-d2521700-c085-11ea-9c21-bd4ccb39872a.png)

     * Masukan data secara manual dalam database agar dapat melakukan login : ![image](https://user-images.githubusercontent.com/62317026/86779574-ef86e580-c085-11ea-848f-48b8beb461d8.png)

     * kemudian melihat dengan menggunakan cmd dengan perintah yang sama dengan saat melihat instalasi. 