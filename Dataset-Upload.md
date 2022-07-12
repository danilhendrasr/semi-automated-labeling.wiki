# Introduction
Fitur ini digunakan untuk menyediakan opsi pengunggahan dataset baru ke CVAT selain melalui mekanisme otomatis menggunakan buffer service serta melalui UI CVAT itu sendiri. Perbedaan fungsionalitas ini dengan UI CVAT adalah fungsionalitas ini akan membuat sebuah repository dataset baru pada GitHub (untuk saat ini terbatas pada GitHub) kemudian dataset tersebut akan dikirim ke CVAT sebagai task baru. 

![image](https://user-images.githubusercontent.com/77626514/178482536-11231dda-0551-48b0-bcff-8a537048dcdb.png)


# Penggunaan
Berikut langkah-langkah untuk menggunakan fungsionalitas ini:
1. Siapkan dataset berupa kumpulan gambar dengan ekstensi `.jpg`, `.jpeg`, atau `.png`;
2. Zip kumpulan gambar tersebut menjadi satu file `.zip`, pastikan tidak ada subfolder yang ikut ter-zip karena limitasi sistem saat ini adalah belum mampu menangani multi-subfolder dataset;
3. Buka UI Streamlit
4. Isi metadata seperti: url repository di mana akan dibuat repo baru di situ, personal access token GitHub, serta tag dan description repo;

![image](https://user-images.githubusercontent.com/45989466/178545581-79c12629-53a6-4ff9-a3b6-68b4270417f2.png)

Untuk personal access token Anda dapat men-generate baru [disini](https://github.com/settings/tokens/new), pastikan scope repo sudah tercentang seperti berikut:

![image](https://user-images.githubusercontent.com/45989466/178546525-9477b687-4f03-4e73-86da-bf9739bcdf11.png)

5. Upload dataset yang memenuhi ketentuan menggunakan tombol yang sudah disediakan;

![image](https://user-images.githubusercontent.com/45989466/177300210-2af1f4f7-e82f-4c51-8021-7bc4ed219342.png)

![image](https://user-images.githubusercontent.com/45989466/177299905-c3cf7dc1-1054-4f0f-8532-3ab3943e3af0.png)

6. Isi metadata CVAT untuk menentukan judul dan label apa saja yang akan dibuat pada task baru;

![image](https://user-images.githubusercontent.com/45989466/178546185-8fa814b8-a0b0-4d45-9bf6-e4eb1452961d.png)

7. Tekan tombol "Upload";
8. Tunggu beberapa saat hingga muncul flash message yang menandakan bahwa upload berhasil.
![image](https://user-images.githubusercontent.com/45989466/178546957-e424a5a5-1074-48ad-9332-0d3f88e148c4.png)

# Alur Sistem
Berikut adalah alur sistem dari halaman ini:
![image](https://user-images.githubusercontent.com/45989466/178545000-c02272f3-4daf-4d2d-86b6-077f2d6e5d95.png)

Fungsionalitas ini memanfaatkan dua class utility, yaitu `Repository` dan `CVAT`. Kedua class tersebut terdapat di sub-directory functions pada root streamlit.
```bash
.
├── functions
|   ├── cvat.py
|   └── repository.py
├── page
|   └── dataset_upload.py
|
└── main.py
```

Kegunaannya adalah sebagai berikut:
- Class `Repository` digunakan untuk menjalankan operasi yang berkaitan dengan git dan dvc seperti create repo, tag, commit, dan push (git push dan dvc push);
- Class `CVAT` digunakan untuk berinteraksi dengan CVAT mulai dari mendapatkan access token hingga membuat task baru dan meng-upload dataset ke task baru tersebut.