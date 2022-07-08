# Introduction

Laman control panel kami sediakan untuk memudahkan user melakukan konfigurasi beberapa hal ketika aplikasi streamlit berjalan seperti git user, dump directory, dan port fiftyone. Ketika user sudah mengisi input-input pada laman ini, nilai input-input tersebut akan disimpan pada session state website dan dapat diakses oleh laman lain melalui objek `st.session_state`.

![control panel](https://user-images.githubusercontent.com/77626514/177917006-b0ab39c2-3390-407d-b4ae-2217d4e88f58.png)


### Git User
Konfigurasi ini digunakan untuk inisialisasi user git pada container yang menjalankan aplikasi streamlit-nya. Hal ini dibutuhkan untuk mencegah terjadinya error berikut,

![image](https://user-images.githubusercontent.com/45989466/177548865-1b26b888-d8c2-446a-a14a-8e0e7eae1bf7.png)

ketika menjalankan operasi yang melibatkan git seperti cloning, commit, tag, dsb.

### Dump Dir
Konfigurasi ini digunakan untuk menentukan di mana aplikasi streamlit harus meng-dump data dalam operasi-operasi seperti download dataset. Konfigurasi ini harus diisi dengan path absolute untuk menghindari error ketika menjalankan operasi yang melibatkan FiftyOne.

Kami merekomendasikan lebih baik diarahkan pada sub-directory pada directory `/tmp`.

### Port
Konfigurasi ini digunakan untuk mengatur beberapa port aplikasi pendukung yang kami gunakan seperti FiftyOne, Flask, dan Dash. Sebagai contoh, ketika user melakukan operasi Label Evaluator yang melibatkan FiftyOne, aplikasi Stremalit akan membaca konfigurasi port FiftyOne dari laman ini untuk menentukan di port berapa harus menjalankan Streamlit.