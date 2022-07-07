# 🚀 **User Journey**

<img width="5472" alt="Semi Automatic Labeling (1)" src="https://user-images.githubusercontent.com/77626514/177550502-83969c96-5216-42e8-8565-8a35d2d8743c.png">

[Image User Journey](https://drive.google.com/file/d/1lyLJNRk7Jnz3h-odNnGedGvOWzpgVbUZ/view?usp=sharing)
<div align="center">

#  _Feature_</div>
<div align="center">

![image](https://user-images.githubusercontent.com/77626514/177728499-9627077d-a8db-406d-8768-414fa52be819.png)</div>

## 📌 **Control Panel**
<div align="center">

![control panel](https://user-images.githubusercontent.com/77626514/177725302-cc633984-fc6f-42d0-98ad-4c3487a17ded.png)</div>

Halaman control panel kami sediakan untuk memudahkan user melakukan konfigurasi beberapa hal ketika aplikasi streamlit berjalan seperti input akses CVAT, git user, dump directory, dan port fiftyone. Ketika user sudah mengisi input-input pada laman ini, nilai input-input tersebut akan disimpan pada session state website dan dapat diakses oleh laman lain melalui objek st.session_state.Berikut [cara pengunaanya](https://docs.google.com/presentation/d/1VZnotYi2Ka9E6fpAyHH2YGONoQmV2y_QT3SaZdT6AB8/edit?usp=sharing)
## 📌 **Input Dataset**

### 🧶 Upload Dataset
<div align="center">


![image](https://user-images.githubusercontent.com/77626514/177336766-219acf08-a2c2-4967-8175-1de931030d74.png)</div>

Pengguna dapat melakukan aksi upload dataset dengan menggunakan page Upload dataset yang sudah disediakan di streamlit untuk penggunaan lengkapnya bisa di cek di slides [Terlampir](https://docs.google.com/presentation/d/1DLl4-vBJ-9YdQHmDEN3P5tc7w5FWQQ7jA96vtc8JjMQ/edit?usp=sharing)



##  📌**Configure Model**

###  🧶 Model Registry
<div align="center">


![image](https://user-images.githubusercontent.com/77626514/177337460-343d4812-679e-47d1-ad4c-4255bbf5b262.png)</div>

Model Registry merupakan fitur yang bertujuan untuk penyimpanan model (registry) dan mengkonfigurasi model pada repository Github, untuk penggunaan lengkapnya bisa di cek slides [Terlampir](https://docs.google.com/presentation/d/1HaOTWZrMgvEmU4WStnQnlUKGTrb2qw7BPQw0ovqO2Go/edit?usp=sharing)

### 🧶 Model Deployment
<div align="center">

![image](https://user-images.githubusercontent.com/77626514/177338672-e339a50f-362b-4779-8733-3151f04b519d.png)</div>

Model Deployment berfungsi untuk meng-Initiate Model ke tools Nuclio yang berfungsi untuk run model engine yang terkonfigurasi dengan CVAT agar dapat menjalankan automatic annotation, untuk penggunaan lengkapnya bisa di cek slides [Terlampir](https://docs.google.com/presentation/d/1F92B8CbKzC8S6AalVAIQHRWIzd2ckZzEOrFJj5iXiG8/edit?usp=sharing)

### 🧶 Automatic Annotation (CVAT)
<div align="center">

![image](https://user-images.githubusercontent.com/77626514/177727563-8a8ebc41-03d5-4ec8-9c78-c619306b566d.png)</div>

Proses anotasi dilakukan menggunakan tools cvat dan dapat melakukan anotasi secara otomatis dengan model yang sebelumnya sudah kita input melalui:
Model Registry, Model Deployment. Berikut [cara penggunaanya](https://docs.google.com/presentation/d/1prSQDTc0-4J0JnkmJZkVJCOkOtNUf1MYXT1XDkQ9ZzQ/edit?usp=sharing)

## 📌**Check & Custom Dataset**
### 🧶 Dataset Splitter
<div align="center">

![image](https://user-images.githubusercontent.com/77626514/177726828-6ffd4266-89f2-4221-b076-832e78b6f2d7.png)</div>

Dataset Splitter ini berfungsi untuk memecah bagian dataset menjadi beberapa bagian sesuai keinginan pengguna secara acak dan berguna juga untuk mengetahui Ground Truth melalui feature dataset quality pada streamlit. Berikut [cara pengunaanya](https://docs.google.com/presentation/d/1ti8yKN-WSYuQ-_ReYNONn6u0hX5BxE-LATISWfK7Pvg/edit?usp=sharing)

### 🧶 Dataset Quality
<div align="center">

![image](https://user-images.githubusercontent.com/77626514/177727032-df6c07bd-7c55-4357-aed2-a00dcb464f5c.png)</div>

Feature Dataset Quality berfungsi untuk mengevaluasi dataset predictions dengan dataset ground-truth. Metric yang digunakan dalam evaluasi adalah mAP. Hasil evaluasi juga selanjutnya dapat ditampilkan di FiftyOne. Berikut [cara menggunakannya](https://docs.google.com/presentation/d/1y8q55BbKl8rdlQ86x4aYddM8fG__lqDXV5DD8flrnYg/edit?usp=sharing)

## 📌**Human Check**
### 🧶 Label Evaluator
<div align="center">

![image](https://user-images.githubusercontent.com/77626514/177343700-8bf06949-0bbc-42db-80eb-c620b8dad45b.png)</div>

Fitur ini dapat digunakan untuk mengevaluasi label/class bounding-box juga dapat melakukan perubahan label/class melalui bantuan FiftyOne+Embedding dengan memberikan tanda(Tag) dan dapat diubah menjadi label/class yang sesuai, untuk penggunaan lengkapnya bisa di cek slides [Terlampir](https://docs.google.com/presentation/d/1fAN1hqjYgT7NTBpYLhrQQrYcoWutwHYYki6CcXFmpL8/edit?usp=sharing)

## 📌 **Versioning*
### 🧶 Dataset Versioning
<div align="center">

![image](https://user-images.githubusercontent.com/77626514/177730347-ff5813ab-bdfd-4080-b0ec-f0480ad35dce.png)</div>

Dataset Versioning ini di buat untuk control versi mengguna DVC yang dapat mengontrol version yang tersambung dengan github repo sebagai remote cloud storage yang akan disambungkan bisa menggunakan azure,s3,google cloud dan data set akan di upload di cloud storage yang akan dipilih. Berikut [cara menggunakannya](https://docs.google.com/presentation/d/1znPo5bafqPF6rqG2QildK97SMt4P7AVSd10Cxkk9EF0/edit?usp=sharing)


### 📌**Tutorial pembuatan Token Access Github**
[Demo Pembuatan Token](https://docs.google.com/presentation/d/1vx1usWWHFnnjei8wRW0To7aFgoDzPmJK1KP5_hc_qco/edit?usp=sharing)


