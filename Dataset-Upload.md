# Introduction
Fitur ini digunakan untuk menyediakan opsi pengunggahan dataset baru ke CVAT selain melalui mekanisme otomatis menggunakan buffer service serta melalui UI CVAT itu sendiri. Perbedaan fungsionalitas ini dengan UI CVAT adalah fungsionalitas ini akan membuat sebuah repository dataset baru pada GitHub (untuk saat ini terbatas pada GitHub) kemudian dataset tersebut akan dikirim ke CVAT sebagai task baru. 

![image](https://user-images.githubusercontent.com/77626514/178482536-11231dda-0551-48b0-bcff-8a537048dcdb.png)


# Penggunaan
Berikut langkah-langkah untuk menggunakan fungsionalitas ini:
1. Siapkan dataset berupa kumpulan gambar dengan ekstensi `.jpg`, `.jpeg`, atau `.png`;
2. Zip kumpulan gambar tersebut menjadi satu file `.zip`, pastikan tidak ada subfolder yang ikut ter-zip karena limitasi sistem saat ini adalah belum mampu menangani multi-subfolder dataset;
3. Buka UI Streamlit
4. Isi metadata seperti: url repository di mana akan dibuat repo baru di situ, personal access token GitHub, branch, serta tag;

![image](https://user-images.githubusercontent.com/45989466/177299737-03189c48-0e94-423b-aa5e-4dba9c134ff5.png)

5. Upload dataset yang memenuhi ketentuan menggunakan tombol yang sudah disediakan;

![image](https://user-images.githubusercontent.com/45989466/177300210-2af1f4f7-e82f-4c51-8021-7bc4ed219342.png)

![image](https://user-images.githubusercontent.com/45989466/177299905-c3cf7dc1-1054-4f0f-8532-3ab3943e3af0.png)

6. Isi metadata CVAT;

![image](https://user-images.githubusercontent.com/45989466/177300090-38623e28-8fac-4082-8ad3-b0c8d36283c4.png)

7. Tekan tombol "Upload";
8. Tunggu beberapa saat hingga muncul flash message yang menandakan bahwa upload berhasil.