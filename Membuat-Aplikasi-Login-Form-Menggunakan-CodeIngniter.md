Sepeti Judul wiki ini, kita akan membuat aplikasi login form dengan Codeigniter, oke langsung saja saya akan menjelaskan secara singkat karna tentunya teman-teman sekalian sudah paham tentang php, codeigniter, dan semacamnya

Buatlah database lalu buat tabel 'user' sesuaikan struktur tabelnya seperti dibawah ini

![](https://user-images.githubusercontent.com/62322848/87025670-e53f2580-c204-11ea-8da5-fd195ee2615b.PNG)

Kemudian Input data kedalam tabel seperti berikut

![](https://user-images.githubusercontent.com/62322848/87025675-e708e900-c204-11ea-803d-b312bc1ed8b3.PNG)

Sesuaikan setting database.php seperti dibawah ini agar dapat membaca database yg sudah kita buat tadi 

![](https://user-images.githubusercontent.com/62322848/87025681-e8d2ac80-c204-11ea-9416-4aa179f48e72.PNG)

Buat M_user.php pada folder models dan buat function get_data agar aplikasi yg kita buat dapat membaca tabel user 

![](https://user-images.githubusercontent.com/62322848/87025685-e96b4300-c204-11ea-8078-2b6c5669b470.PNG)

Buat login.php pada Controllers dan buat function index, login dan logout 

![](https://user-images.githubusercontent.com/62322848/87025687-ea03d980-c204-11ea-8a9c-1797d68008a2.PNG)

buat juga user.php pada controllers isikan codingan seperti dibawah. 

![](https://user-images.githubusercontent.com/62322848/87025692-eb350680-c204-11ea-98cd-5c61825a82f0.PNG)

buat user_form.php difolder views dan isikan coding dibawah untuk tampilan awal form 

![](https://user-images.githubusercontent.com/62322848/87025697-ebcd9d00-c204-11ea-8327-7893cc1ff0b9.PNG)

buat user_view.php difolder views isikan coding dibawah untuk tampilan home Screenshot (34)

![](https://user-images.githubusercontent.com/62322848/87025617-d789a000-c204-11ea-9f1e-25dcdc709564.PNG)

Hasilnya akan seperti ini ; 
Tampilan awal form 

![](https://user-images.githubusercontent.com/62322848/87026081-6eeef300-c205-11ea-91fc-650ada22e94c.PNG)

Tampilan ketika klik button login tetapi kita belom mengisikan email dan password 

![](https://user-images.githubusercontent.com/62322848/87026087-70202000-c205-11ea-9d6a-fdd075de09a9.PNG)

Tampilan ketika password/email kita salah 

![](https://user-images.githubusercontent.com/62322848/87026052-64ccf480-c205-11ea-8740-86a92f175484.PNG)

Tampilan Home 

![](https://user-images.githubusercontent.com/62322848/87026079-6e565c80-c205-11ea-8b9b-aa15d0c650c4.PNG)
