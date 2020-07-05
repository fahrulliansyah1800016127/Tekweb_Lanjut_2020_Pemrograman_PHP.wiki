## Pertama Membuat Tabel untuk Users
Membuka Phpmyadmin, kemudian membuat tabel bernama users dengan 11 kolom. Kemudian, membuat skema tabelnya seperti ini:
![image](https://user-images.githubusercontent.com/62322596/86530069-bc0a5680-bedf-11ea-934c-86edabb04cc6.png)

Masuk ke menu Insert, kemudian isi data user pertama yang akan kita pakai untuk uji coba aplikasi seperti ini (password diisi dengan hash untuk keamanan, jika suatu saat ada orang yang berhasil membobol aplikasi. Maka Si pembobol tidak akan tahu password-nya.
![image](https://user-images.githubusercontent.com/62322596/86530204-e4468500-bee0-11ea-9430-4d4044181a91.png)

## Kedua Membuat Model User
Membuat model baru di dalam folder application/models/ dengan nama User_model.php.
![image](https://user-images.githubusercontent.com/62322596/86530343-3c31bb80-bee2-11ea-9e6c-a5465ff092f5.png)

## Ketiga Membuat Controller Login
Membuat controller baru, di dalam folder controllers/admin/ dengan nama Login.php.
![image](https://user-images.githubusercontent.com/62322596/86530505-6fc11580-bee3-11ea-9dc2-b139dc43e802.png)