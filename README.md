# praktikum_api_crud

# TUJUAN PRAKTIKUM
- Memahami konsep penggunaan API eksternal dalam aplikasi Flutter.

- Menerapkan operasi CRUD (Create, Read, Update, Delete) menggunakan endpoint REST.

- Mengelola status loading, error, dan validasi form.

- Menyusun UI sederhana untuk menampilkan dan mengelola data pengguna.

# DASAR TEORI
- API: antarmuka yang memungkinkan dua aplikasi berkomunikasi.

- REST: gaya arsitektur untuk layanan web. Gunakan HTTP verbs (GET, POST, PUT, DELETE).

- JSON: format data ringan untuk pertukaran data. API biasanya mengirim/terima JSON.

- http package (Flutter): library untuk melakukan request HTTP. Fungsi utama: get, post, put, delete.

# LANGKAH LANGKAH IMPLEMENTASI
1. persiapan proyek
membuat project baru dengan nama praktikum_api_crud lalu menambahkan denpendecy dipubspec.yaml
![persiapan](img/image.png)

2. menambahkan model user
menambahkan file model user yang digunakan untuk isi kelas user dengan field id, email, firstname, lastname, avatar untuk melakukan parsing json dari endpoint
![modeluser](img/image2.png)

3. implementasi servise API
menambahkan api service yang digunakan untuk create read update delete dan menangani kode status response untuk menilai sukses atau gagal
![serviceAPI](img/image3.png)

4. implementasi daftar user(read)
difile main menambahkan userlistpage yang digunakan futurebuilder untuk menampilkan  daftar user, lalu menampilkan pesan eror
![read](img/image4.png)

5. implementasi tambah user
menambahkan fitur create di file adduserpage dengan validasi kedua field tidak boleh kosong, jika sukses mengembalikan ke halaman sebelumnya
![update](img/image5.png)

6. implementasi edit user
didalam file edit user menambahkan class edituserpage dan fungsi updateuser yang digunakan untuk mengupdate user dihalaman utama
![edit](img/image6.png)

7. implementasi hapus user
memanggil apiservise.delete pada main yang digunakan untuk menghapus user, fungsi deleteuser akan mengirim request ke endpoint
![delete](img/image7.png)

# ANALISIS KODE
1. api_service.dart, fungsi fetchUsers(), createUser(), updateUser(), dan deleteUser() digunakan untuk menghubungkan aplikasi dengan API menggunakan metode HTTP seperti GET, POST, PUT, dan DELETE.

2. user_model.dart berisi class User yang berfungsi memetakan data JSON dari API menjadi objek agar mudah diolah di aplikasi.

3. add_user_page.dart menangani proses Create, dengan form input dan validasi agar data tidak kosong sebelum dikirim ke API.

4. edit_user_page.dart digunakan untuk Update, yaitu memperbarui data user berdasarkan ID dengan menampilkan data awal di form.

5. main.dart berperan sebagai halaman utama untuk menampilkan daftar user (Read) dan mengatur navigasi antar halaman. Selain itu, fungsi hapus user (Delete) juga dikelola di sini dengan dialog konfirmasi sebelum eksekusi.

# OUTPUT
1. home/read user
![read](img/output1.jpg)

2. create user
![read](img/output.jpg)

3. edit user
![read](img/output2.jpg)

4. delete user
![read](img/output3.jpg)

# KESIMPULAN
Dari hasil praktikum yang telah dilakukan, dapat disimpulkan bahwa penggunaan API eksternal dalam Flutter memungkinkan aplikasi berinteraksi langsung dengan server untuk mengambil dan mengirim data. Melalui penerapan operasi CRUD (Create, Read, Update, Delete) pada endpoint https://reqres.in, mahasiswa dapat memahami cara kerja komunikasi antara aplikasi dan API menggunakan HTTP request."# prak-CRUD-API"  
