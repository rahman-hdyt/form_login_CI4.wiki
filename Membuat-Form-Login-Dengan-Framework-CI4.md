### Langkah-langkahnya sebagai berikut :
1. Download framework CI4 beserta template boostrap form login. linknya : https://github.com/codeigniter4/framework/archive/v4.0.3.zip. 
Untuk template form login sendiri bebas, disini saya menggunakan stisla, linknya : https://github.com/stisla/stisla/archive/master.zip
2. Extract file .zip framework-4.0.3.zip kemudian paste ke xampp/htdocs/. Ubah nama framework sesuai keinginan, disini saya memberikan nama login_form.

![image](https://user-images.githubusercontent.com/62318109/86606560-59de4e00-bfd2-11ea-9b96-8f272be8e2fc.png)

3. Coba jalankan frameworknya di browser, jangan lupa hidupkan xampp. Jalankan dengan alamat localhost/form_login/public/. Maka tampilannya akan seperti berikut :
 ![image](https://user-images.githubusercontent.com/62318109/86607099-0d474280-bfd3-11ea-9831-421ce6f29021.png)

4. Extract file stisla_master.zip kemudian buka foldernya.

![image](https://user-images.githubusercontent.com/62318109/86607301-4bdcfd00-bfd3-11ea-9a2b-f0ef765ceab5.png)

5. Copy folder .github, assets, dev, pages, dan source saja kedalam xampp/htdocs/login_form/public/.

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




