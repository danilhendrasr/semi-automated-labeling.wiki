# Introduction

Laman control panel kami sediakan untuk memudahkan user melakukan konfigurasi beberapa hal ketika aplikasi streamlit berjalan seperti git user, dump directory, dan port fiftyone. Ketika user sudah mengisi input-input pada laman ini, nilai input-input tersebut akan disimpan pada session state website dan dapat diakses oleh laman lain melalui objek `st.session_state`.

![image](https://user-images.githubusercontent.com/77626514/177927110-be168ec2-2151-4d83-a63c-6825b9e7c94d.png)


## CVAT Authentications
Digunakan untuk operasi-operasi yang membutuhkan interaksi dengan CVAT, terdapat 3 konfigurasi yang dapat diatur, yaitu host, username, dan password. Untuk host, pastikan tidak meng-inputkan URL dengan trailing slash, input yang benar adalah sebagai berikut:

![image](https://user-images.githubusercontent.com/45989466/178203126-10dae476-664e-425d-ba06-bb3006e4cde8.png)

Ketika pengguna sudah mengisi ketiga input dari konfigurasi CVAT ini, sistem tidak langsung mengirim request ke CVAT yang dituju untuk mendapatkan access token. Melainkan sistem hanya akan mengirim request ke CVAT setiap kali ada operasi yang menggunakan class `CVAT`, sehingga terdapat sedikit ketidak efisienan yaitu access token CVAT tidak digunakan ulang untuk semua operasi.

## Git User
Konfigurasi ini digunakan untuk inisialisasi user git pada container yang menjalankan aplikasi streamlit-nya. Hal ini dibutuhkan untuk mencegah terjadinya error berikut,

![image](https://user-images.githubusercontent.com/45989466/177548865-1b26b888-d8c2-446a-a14a-8e0e7eae1bf7.png)

ketika menjalankan operasi yang melibatkan git seperti cloning, commit, tag, dsb.

## Directory Configurations
Konfigurasi ini digunakan untuk menentukan di mana aplikasi streamlit harus meng-dump data dalam operasi-operasi seperti download dataset, download annotator model, dsb. Konfigurasi ini harus diisi dengan path absolute untuk menghindari error ketika menjalankan operasi yang melibatkan FiftyOne.

### Serverless Directory
Directory tempat sistem meng-clone annotator model lalu dilanjutkan dengan men-deploy model tersebut.

### Dump Directory
Directory tempat sistem meletakkan segala bentuk file yang perlu di-download, misalkan ketika perlu melakukan clone repo, maka repo akan di-clone di directory ini. Lalu, ketika perlu men-download dataset, maka dataset tersebut akan disimpan sementara pada directory ini.

Kami merekomendasikan lebih baik diarahkan pada sub-directory pada directory `/tmp`.

### Cleanup
Tombol ini jika diklik akan menghapus semua item di dalam dump directory, be careful when using this!


## Port
Konfigurasi ini digunakan untuk mengatur beberapa port aplikasi pendukung yang kami gunakan seperti FiftyOne, Flask, dan Dash. Sebagai contoh, ketika user melakukan operasi Label Evaluator yang melibatkan FiftyOne, aplikasi Stremalit akan membaca konfigurasi port FiftyOne dari laman ini untuk menentukan di port berapa harus menjalankan Streamlit.