# Semi-Automated Labeling

Semi automated Labelling adalah proyek intern MBKM Batch 2 sebagai solusi untuk memudahkan proses anotasi dataset dengan mengotomasi sebagian pekerjannya, prakiraan awal solusi ini dapat membuat proses anotasi dataset menjadi 3-5x lebih cepat daripada manual labelling.

Secara keseluruhan, terdapat 4 services yang perlu dijalankan untuk semi-automated labeling, yakni CVAT, Streamlit, Flask, dan Dash.

# CVAT Installation

Instalasi CVAT dapat dilihat pada [Link Ini](https://intern2.gitbook.io/dataops/pt8b8gSk4P3L6QrfpU0Q/)



(Isi disini @dwi)

# Menjalankan Streamlit, Flask, dan Dash
Service Streamlit, Flask, dan Dash dapat dijalankan dengan menjalankan script `run_streamlit.sh`, `run_flask.sh`, dan `run_dash.sh`. Ketiga service Streamlit, Flask, dan Dash perlu dijalankan secara paralel dan mempunyai akses ke storage Fiftyone yang sama.

Apabila ingin menjalankan Streamlit, Flask, dan Dash pada Docker container, pastikan untuk menggunakan tag `--ipc=host` untuk menghindari adanya error PyTorch saat melakukan perhitungan embedding, menggunakan tag `--net host` untuk dapat mengakses ip/url dari dalam docker.

```
docker pull jstnxu/semi-automated-labeling
docker run -it --rm -p 6000-6005:6000-6005 -v $(pwd):/home --ipc=host --net=host jstnxu/semi-automated-labeling
```

Secara default, port `6001` akan digunakan sebagai server Flask, port `6002` akan digunakan sebagai session Fiftyone, port `6003` akan digunakan sebagai server Dash, port `6004` sebagai port Streamlit, port `8080` sebagai server CVAT, dan port `8070` sebagai server Nuclio.

**NB: Beberapa bagian implementasi dari Semi-Automated Labeling masih _hard code_. Mengganti default port/url/directory dapat saja berdampak pada kegagalan beberapa fungsi dari Semi-Automated Labeling.**
