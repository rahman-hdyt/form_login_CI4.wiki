### Langkah-langkahnya sebagai berikut :
1. Download framework CI4 beserta template boostrap form login. linknya : https://github.com/codeigniter4/framework/archive/v4.0.3.zip. 
Untuk template form login sendiri bebas, disini saya menggunakan stisla, linknya : https://github.com/stisla/stisla/archive/master.zip
2. Extract file .zip framework-4.0.3.zip kemudian paste ke xampp/htdocs/. Ubah nama framework sesuai keinginan, disini saya memberikan nama form_login.

![image](https://user-images.githubusercontent.com/62318109/86606560-59de4e00-bfd2-11ea-9b96-8f272be8e2fc.png)

3. Coba jalankan frameworknya di browser, jangan lupa hidupkan xampp. Jalankan dengan alamat localhost/form_login/public/. Maka tampilannya akan seperti berikut :
 ![image](https://user-images.githubusercontent.com/62318109/86607099-0d474280-bfd3-11ea-9831-421ce6f29021.png)

4. Extract file stisla_master.zip kemudian buka foldernya.

![image](https://user-images.githubusercontent.com/62318109/86607301-4bdcfd00-bfd3-11ea-9a2b-f0ef765ceab5.png)

5. Copy folder .github, assets, dev, pages, dan source saja kedalam xampp/htdocs/form_login/public/.

![image](https://user-images.githubusercontent.com/62318109/86607877-0240e200-bfd4-11ea-9464-506754575fb2.png)

6. Buka folder login_form di text editor apa saja, disini saya mennggunakan visual studio code. Buat folder baru di folder app/view dengan nama templates

![image](https://user-images.githubusercontent.com/62318109/86608305-872bfb80-bfd4-11ea-80dc-a37a1194a113.png)

7. Buat file content.php, header.php, wrapper.php, dan footer.php didalam folder templates tadi.

![image](https://user-images.githubusercontent.com/62318109/86608602-f43f9100-bfd4-11ea-8a42-d59b6f5070ce.png)

8. Buat 2 file di app/views (bukan di folder templates) dengan nama login.php dan register.php.

![image](https://user-images.githubusercontent.com/62318109/86608856-484a7580-bfd5-11ea-9e08-491805479ec1.png)

9. Cari file dengan nama auth_login.html di folde public/pages kemudian block semua script lalu copy dan paste ke file login.php di foler Views.

![image](https://user-images.githubusercontent.com/62318109/86609246-e8080380-bfd5-11ea-99fe-a5f86cf4c704.png)

10. Pisahkan antara header, body, dan footer. Cut header dan pastekan ke dalam file header.php didalam folder templates, begitu juga dengan footer. Kecuali body tetap didalam file login.php.

![image](https://user-images.githubusercontent.com/62318109/86609674-72506780-bfd6-11ea-9396-0826c069c1d3.png)

11. Buka file content.php lalu berikan code :

![image](https://user-images.githubusercontent.com/62318109/86722734-61910780-c051-11ea-8fc6-b37bd1886cac.png)

Buka file wrapper.php lalu berikan code : 

![image](https://user-images.githubusercontent.com/62318109/86722864-8a190180-c051-11ea-917f-fa7d9fd971cf.png)

wrapper.php digunakan untuk memanggil header.php, content.php, dan footer.php yang akan tampil sebagai UI di form login.

11. Buat file baru difolder Controllers dengan nama User.php. Berikan code : 

![image](https://user-images.githubusercontent.com/62318109/86723310-fac01e00-c051-11ea-83d6-40b4c918ffac.png)

function index berfungsi untuk memberikan title/judul web ketika dibuka dibrowser dan juga menjalankan variabel tampil di file content.php serta menampilkan (echo) form login dibrowser.

12. Lakukan configurasi pada bagian Routes.php pada folder /config. Configurasinya sebagai berikut : 

![image](https://user-images.githubusercontent.com/62318109/86725123-9605c300-c053-11ea-8aeb-00fa7a22f21a.png)

Ubah Home menjadi user (*Lihat komentar).

13. Coba jalankan program pada browser, maka tampilannya sementara sebagai berikut : 
![image](https://user-images.githubusercontent.com/62318109/86778026-1512ef80-c084-11ea-9f4d-b1ab2916b9cf.png)
Tampilan diatas masih belum benar karena program belum men-load file css nya.

14. Buka file header.php, lalu tambahkan code : "<?= base_url('template') ?>" seperti berikut
![image](https://user-images.githubusercontent.com/62318109/86787477-5230af00-c08f-11ea-8eb7-a12bf5397d53.png)
Tambahkan juga code tersebut didalam file footer.php, seperti berikut :

![image](https://user-images.githubusercontent.com/62318109/86796124-780e8180-c098-11ea-8dc4-5ed6db86252a.png)

15. Refresh kembali tampilan form login di browser anda, sehingga tampilannya seperti berikut :

![image](https://user-images.githubusercontent.com/62318109/86787083-ecdcbe00-c08e-11ea-8308-a9b5dbd7a90d.png)

16. Tambahkan gambar logo dan background untuk memperbagus tampilan. Tammbahkan code berikut untuk menampilkan logo, dengan catatan gambar sudah ada di folder assets.

![image](https://user-images.githubusercontent.com/62318109/86798101-9e352100-c09a-11ea-8699-e134af0bfe94.png)

Tambahkan juga code berikut pada header:

![image](https://user-images.githubusercontent.com/62318109/86798627-2f0bfc80-c09b-11ea-9bf8-95423e3a56ac.png)

Sehingga tampilannya seperti berikut : 

![image](https://user-images.githubusercontent.com/62318109/86798690-4519bd00-c09b-11ea-9bba-5dd78a33be6b.png)

17. Selanjutnya membuat tampilan halaman register.Cari file auth-register.html.

![image](https://user-images.githubusercontent.com/62318109/86800629-6e3b4d00-c09d-11ea-8a2b-bf9d340e8ac6.png)

18. Copy cukup bagian body saja kedalam file register.php.

![image](https://user-images.githubusercontent.com/62318109/86801215-fae60b00-c09d-11ea-8e83-412790103ebe.png)

19. Atur link dari login.php agar ter-direct ke register.php. (*Bagian base_url)

![image](https://user-images.githubusercontent.com/62318109/86803227-fcb0ce00-c09f-11ea-829e-84c8b59cbc26.png)

20. Tambahkan method register pada Controllers/user.php.

![image](https://user-images.githubusercontent.com/62318109/86803562-4d282b80-c0a0-11ea-85ee-112ac4c79b33.png)

21. Coba jalankan kembali form login di browser kemudian klik creat now atau buat sekarang. Sehingga tampilna register muncul sebagai berikut : 

![image](https://user-images.githubusercontent.com/62318109/86803809-88c2f580-c0a0-11ea-9465-d2696c1a8ad1.png)

22. Buka localhost/phpmyadmin atau sqlyog, buat database untuk menampung data registrasi serta proses validasi data ketika login. Buat database dan tabelnya seperti berikut :

![image](https://user-images.githubusercontent.com/62318109/86885226-15ac9400-c11f-11ea-908d-208863cddf96.png)

Disini saya menggunakan email sebagai primary key karena ketika akan melakukan validasi akan melakukan authentifikasi terhadap email.
Lakukan configurasi pada App/Config/database.php sebagai berikut : 

![image](https://user-images.githubusercontent.com/62318109/86889784-82775c80-c126-11ea-8a81-09ba63bc88a8.png)

Ini dilakukan agar aplikasi form_login terkoneksi dengan database yang telah dibuat.

23. Buka register.php, berikan code : action="<?= base_url('user/regis') ?>" pada tag form
 
![image](https://user-images.githubusercontent.com/62318109/86885648-d7fc3b00-c11f-11ea-8d74-9db394c7b389.png)

Kemudian buat file M_User.php di App/Models. Isi dari file M_User.php adalah code proteksi terhadap tabel user, primary key, dan data lainnya.

![image](https://user-images.githubusercontent.com/62318109/86886140-97e98800-c120-11ea-99d9-a22ae9a8bb8c.png)

Fungsi variabel $allowedfields adalah membatasi data yang ditampilkan didalam databse ketika proses registrasi berjalan.

24. Buat method regis didalam controller user.php, karena didalam register.php method regis sudah dipanggil namun method tersebut belum dibuat sebelumnya. Untuk codenya sebagai berikut : 

![image](https://user-images.githubusercontent.com/62318109/86886433-1f36fb80-c121-11ea-9b66-33ffc9034c85.png)
![image](https://user-images.githubusercontent.com/62318109/86886480-32e26200-c121-11ea-9eae-f0609418ef3f.png)
![image](https://user-images.githubusercontent.com/62318109/86886551-56a5a800-c121-11ea-9dad-c123241eecba.png)

Didalam method regis terdapat variabel $userModel untuk men-load model M_User.php, variabel $now untuk configurasi tahun, tanggal, dan hari registrasi, variabel $valid untuk melakukan validasi ketika melakukan registrasi, misalnya ketika tidak/lupa menginputkan nama atau email atau password maka registrasi tidak akan berjalan, sebagai contoh seperti berikut : 

![image](https://user-images.githubusercontent.com/62318109/86888708-d3865100-c124-11ea-93f8-cb9e26edb273.png)

Saya akan melakukan registrasi tanpa menginputkan apapun, maka sistem akan melakukan validasi dan akan muncul tampilan seperti dibawah : 

![image](https://user-images.githubusercontent.com/62318109/86888804-003a6880-c125-11ea-8109-94bc07bfa9ed.png)

Itu adalah fungsi dari perintah "rules => required". Selain itu diberikan juga rules is_unique pada email, maksudnya adalah email yang akan diinputkan ketika registrasi tidak boleh sama, atau tidak boleh digunakan  lebih dari satu kali. Kemudian diberikan fungsi if(!$valid) artinya ketika melakukan registrasi data yang diinputkan tidak valid, maka akan muncul error, kemudian else atau jika valid maka data akan masuk ke variabel $data, dan akan dimunculkan session berisi pop up "Selamat Registrasi Berhasil".

![image](https://user-images.githubusercontent.com/62318109/86889625-42b07500-c126-11ea-83d8-c4a8a86a2e0c.png)

Semua data user yang telah diinputkan telah direkam didalam database.

![image](https://user-images.githubusercontent.com/62318109/86889968-d1bd8d00-c126-11ea-9215-8ce137019203.png)

26. Buat file baru bernama koneksi.php di dalam folder form_login. codenya sebagai berikut : 

![image](https://user-images.githubusercontent.com/62318109/86991951-8b216e80-c1ca-11ea-96f6-c60d0eb4d106.png)

Code tersebut untuk mengkoneksi form login dengan database form_login_db.

26. Masukkan code berikut ke dalam login.php sebagai code validasi yang akan memunculkan alert jika email atau password yang dimasukkan salah : 

![image](https://user-images.githubusercontent.com/62318109/86991854-4a295a00-c1ca-11ea-928c-896f42f21d45.png)

Untuk keterangan fungsi setiap code ada di komentar.

27. Buat halaman dashboard/home (terserah) sebagai halaman direct dari form login. Disini saya menggunakan dashboard dari stisla. Kemudian berikan code agar ketika berhasil login program mendirect ke halaman dashboar : 

![image](https://user-images.githubusercontent.com/62318109/86992854-ae4d1d80-c1cc-11ea-9ee1-2eba205781fc.png)

Nama halaman dashboard saya index-0.html dan saya mengaksesnya dari folder template/pages/index-0.html.

28. Jalankan program, kemudian coba masukkan email atau password yang salah, dan hasilnya seperti berikut : 

![image](https://user-images.githubusercontent.com/62318109/86993094-4f3bd880-c1cd-11ea-9e96-f72f6f71bfe5.png)

Kemudian masuk dengan email atau password yang benar maka hasilnya sebagai berikut : 

![image](https://user-images.githubusercontent.com/62318109/86993122-62e73f00-c1cd-11ea-9d77-ebc00ec46d2c.png)

29. Sekian wiki tentang membuata form login dengan Codeigneither 4, Semoga bermanfaat Assalamualaikum Warahmatullahi Wabarokatuh.....





















 




