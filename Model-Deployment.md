## 📌 Introduction

**Model deployment** merupakan fungsi untuk mendeploy model pada service Nuclio. Model yang sudah dideploy dan berjalan pada service Nuclio selanjutnya dapat digunakan oleh CVAT untuk keperluan anotasi dataset menggunakan model AI. Mekanisme model deployment dapat dilihat pada gambar dibawah:

![image](https://user-images.githubusercontent.com/39303602/179163216-296f96dc-aa30-45b7-850d-ca32d88719cb.png)

Fungsi **Model Deployment** sangat terkait dengan fungsi **Model Registry**. Fungsi ini akan menggunakan script `function.yaml` yang ada pada Model Registry sebagai konfigurasi dalam membuat model container (nuclio container). Container ini selanjutnya akan menggunakan script `main.py` untuk dapat load dan inference model pada dataset. 

## 🧶 How to Use Model Deployment

### 1. Input Repository Model Registry
Pengguna dapat menginput link repository model registy beserta PAT (Personal Access Token). Fungsi ini selanjutkan akan menampilkan list tag release pada kolom **Model Tag**.

### 2. Deploy Model
Saat pengguna menekan tombol **Deploy Model**, fungsi akan meng-clone repository model dan mem-build container nuclio. Setelahnya, pengguna dapat memantau pada terminal atau dashboard nulcio yang dapat diakses pada `localhost:8070`. Tampilan dashboard nuclio dapat dilihat pada gambar dibawah:

![image](https://user-images.githubusercontent.com/39303602/179166394-f79a6681-f65a-4ec5-8732-863c03568281.png)

### 3. Is My Model Running?
Status model running atau gagal dapat dilihat di dashboard nulcio. Dapat terlihat pada gambar diatas, model `yolov5-demo` mempunyai status **Running**, sedangkan model `detr-5` mempunyai status **Error**.

User dapat menghapus model yang gagal dengan menekan tombol **tiga titik**, kemudian click **delete**. Lebih jelas, lihat gambar dibawah:

![image](https://user-images.githubusercontent.com/39303602/179167939-01fd92c8-6f25-4806-800b-98796308d594.png)


