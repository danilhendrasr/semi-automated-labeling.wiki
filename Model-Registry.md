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







