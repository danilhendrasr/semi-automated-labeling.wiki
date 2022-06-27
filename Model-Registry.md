## 📌 Introduction

**Model Registry** merupakan fitur yang bertujuan untuk penyimpanan (registry) konfigurasi model pada repository Github. Konfigurasi model yang disimpan merupakan model yang akan dideploy di CVAT. Untuk mempermudah pembuatan model registry, penulis telah menyiapkan [Github Repostiroy Template](https://github.com/ruhyadi/model-registry-cvat-template) yang dapat dijadikan acuan.

## 🧶 How to Create Model Registry

Berikut merupakan tahapan pembuatan model registry, dalam tahap ini digunakan model YOLOv5 sebagai contoh:

#### 1. Forking dan Clone [Model Registry Template](https://github.com/ruhyadi/model-registry-cvat-template)

```bash
git clone https://github.com/username/model-registry-cvat-template ./yolov5
cd yolov5
```

#### 2. Copy semua code depedensi dari YOLOv5 kedalam folder `yolov5`.

```bash
.
├── .github
|   └── workflows/ci.yaml
├── assets
├── data
├── models
├── utils
├── detect.py
├── export.py
├── hubconf.py
├── requirements.txt
├── setup.cfg
├── train.py
├── tutorial.ipynb
├── val.py
|
├── Dockerfile
├── function.yaml
├── main.py
├── model_handler.py
|
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

#### 3. Konfigurasi `Dockerfile`

Tidak ada konfigurasi khusus pada `Dockerfile` agar model dapat dideploy di CVAT. Pengguna dapat menggunakan konfigurasi `Dockerfile` secara umum untuk deploy model.

#### 4. Konfigurasi `function.yaml`

`function.yaml` merupakan script yang berisi konfigurasi fungsi deployment nuclio. Penulis telah membuat `#TODO:` yang pengguna dapat ikuti. 

**NOTE:** pada bagian key `spec.build.baseImage`, pengguna dapat mengisi value `username/model-name:version`. Untuk bagian `version` dapat diisi dengan versio pertama dari model (contoh: `v1.0`). Untuk selanjutnya, bagian `version` dapat diabaikan, karena akan terisi otomatis oleh **Fungsi Model Deployment**.

#### 5. Konfigurasi `main.py`

`main.py` merupakan script yang berisi konfigurasi inisiasi dan inferensi model. Penulis telah membuat `#TODO:` yang pengguna dapat ikuti. Perlu diperhatikan bahwa `main.py` akan depend terhadap `model_handler.py` untuk proses load dan inference model.

#### 6. Konfigurasi `model_handler.py`

`model_handler.py` merupakan script yang digunakan sebagai utilitas dalam load dan inference model. Proses load/inference model membutuhkan depedensi kode lainnya, sehingga `model_handler.py` dibuat untuk mengatasi hal tersebut.

#### 7. Konfigurasi `.github/workflows/ci.yaml`

`ci.yaml` berisi konfigurasi github action. Action akan ter-trigger oleh Github Release. Tujuan dari github action adalah untuk: 

- Build Docker Image
- Debug model in nuclio container
- Delete release if one function failure

**NOTE:** `ci.yaml` akan sangat berguna jika dipadukan dengan **Fungsi Model Registry** dan **Model Deployment** pada Streamlit.

## 💽 Regist Model Weights with Model Registry Function

Berikut dokumentasi penggunaan Fungsi Model Registry pada Streamlit. Fungsi ini dapat digunakan jika pengguna sudah membuat repository model sesuai dengan langkah diatas.

<div align="center">

![image](https://user-images.githubusercontent.com/39303602/175861502-c73ba641-bbb5-4f40-b963-62c64b446d27.png)

</div>

**Keterangan:** 

- **Repository URL**: URL repository dari model registry yang sudah dibuat
- **Personal Access Token**: Token Github untuk keperluan clone dan release model, dapat dibuat pada [link berikut](https://github.com/settings/tokens).
- **Branch/Tag**: Branch dari repository yang akan di-clone.
- **Release Title**: Judul Github Release, lebih baik jika disesuaikan dengan tag
- **Release Description**: Deskripsi release model, dapat disesuaikan sendiri
- **Release Tag**: Github tag, disarankan untuk mengikuti [semantic versioning](https://semver.org)
- **Model Asset(s)**: Model weights yang akan digunakan

## ⚙️ CI Github Actions

Saat pengguna menggungah model weights menggunakan **Fungsi Model Registry**, github release akan terbuat dan github actions akan ter-trigger. Flow dari github actions dapat dilihat pada gambar dibawah:

<div align="center">

![image](https://user-images.githubusercontent.com/39303602/175862718-68c7eeec-6e6a-4580-8a26-f153a79c3edc.png)

![image](https://user-images.githubusercontent.com/39303602/175862854-656acd95-e2b6-4b87-9f32-6917e80c8ca8.png)

</div>

Tujuan dari Github Actions adalah untuk debug model apakah bisa di-deploy di CVAT (menggunakan Nuclio) atau tidak. Jika model lolos debug makan model tersebut dapat dipastikan bisa di-deploy di CVAT.