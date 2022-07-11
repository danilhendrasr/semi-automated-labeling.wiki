# Introduction

Label evaluator merupakan halaman untuk melakukan evaluasi dan perbaikan bounding boxes dataset. Pada halaman label evaluator, user dapat melakukan filter bounding boxes berdasarkan _**embeddings**_, _**uniqueness**_, dan _**normalized square root area**_ pada halaman Plotly Dash. Kemudian, untuk setiap bounding boxes yang telah difilter akan ditampilkan pada halaman Fiftyone. Pada halaman Fiftyone, user dapat melakukan label tagging untuk setiap bounding boxes. Bounding boxes yang telah di-label tagging dapat diperbaiki labelnya sesuai dengan yang diinginkan melalui Streamlit dan hasilnya dapat dikirimkan kembali ke CVAT.

![image](https://user-images.githubusercontent.com/56458008/177896166-1c4c0769-a8af-4a7a-8ef9-acf3e255a7d3.png)

# Usage

![image](https://user-images.githubusercontent.com/56458008/177899255-ecd8d65c-e8bb-4411-a9b9-7fa9ea1ddf07.png)

Pertama-tama, user dapat memasukkan nilai `Task Id` dan threshold NMS yand diinginkan. Kemudian, user menekan tombol `Preview Labels`, maka kemudian akan terbuka dua buah tab baru Plotly Dash dan Fiftyone.

![image](https://user-images.githubusercontent.com/56458008/177899534-1ef66e0f-7ae7-4be5-b6ad-38125a3a41c3.png)

Halaman Plotly Dash dan Fiftyone dapat diakses melalui link yang tertera seperti gambar diatas.

![image](https://user-images.githubusercontent.com/56458008/177913669-0fb6e414-5d46-41c5-beff-012002a8afc1.png)

Pada halaman Plotly Dash akan terdapat sekumpulan titik yang merepresentasikan embeddings dari masing-masing bounding boxes. User dapat memilih embeddings yang akan ditampilkan menggunakan lasso tool, dan bounding boxes dari embeddings terpilih akan terupdate secara otomatis pada halaman Fiftyone. Selain itu, dibagian bawah pada halaman Plotly Dash terdapat dua buah slider yang dapat melakukan filtering by uniqueness dan normalized square root area.

Untuk melakukan label tagging pada bounding boxes, centang bounding boxes kemudian masuk ke bagian `tag samples or labels`. Kemudian, pada bagian `labels` masukkan tag yang diinginkan.

![User Flow](https://user-images.githubusercontent.com/56458008/177915881-874d93c8-549a-4e1a-947c-e32fc0a14d44.png)

Setelah melakukan label tagging, tekan tombol `Save Label Tags` pada halaman Streamlit. Setelah itu, pada bagian Label Changer akan otomatis tersedia `label tag` sesuai dengan yang sudah ditambahkan pada halaman Fiftyone sebelumnya.

![image](https://user-images.githubusercontent.com/56458008/177921998-4f89a46c-b1c2-4436-a75a-817187068871.png)

Pilihlah `label tag` dan label tujuan yang diinginkan. Kemudian, pilih `Convert Label`, maka semua gambar dengan `label tag` terpilih akan berubah menjadi label tujuan yang telah ditentukan.

---

# Technical Documentation

![Process Flow](https://user-images.githubusercontent.com/56458008/178172842-7b909462-a1cc-4835-aabb-5e00958761b1.jpg)

## Default Port

| Application | Default Port |
|:-----------:|:------------:|
| Flask       | 6001         |
| Fiftyone    | 6002         |
| Plotly Dash | 6003         |

Please check [apps/dash/config.py](https://github.com/danilhendrasr/semi-automated-labeling/blob/restructure/apps/dash/config.py) for more informations.

# API

| Method | Route                      | Request                               | Description                                                                                                                                           |
|:------:|----------------------------|---------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|
| `GET`  | `/fiftyone/<name>`         | -                                     | Redirect to fiftyone tab wtih `<name>` dataset.                                                                                                       |
| `GET`  | `/embedding/<name>`        | -                                     | Redirect to plotly dash tab with `name` embeddings.                                                                                                   |
| `POST` | `/compute`                 | <pre>'name': str</pre>                | Compute `name` dataset uniqueness and embeddings. Then saved `name` dataset information, uniqueness, and embeddings to `name.pickle` at cache folder. |
| `POST` | `/fiftyone/update`         | <pre>'name': str<br>'ids': list</pre> | Update current fiftyone session to `name` dataset and view to selected patches `ids`.                                                                 |
| `POST` | `/fiftyone/save/view`      | -                                     | Save fiftyone session view.                                                                                                                           |
| `POST` | `/delete/cache`            | -                                     | Delete cache folder files.                                                                                                                            |
| `POST` | `/fiftyone/delete/dataset` | -                                     | Delete all fiftyone dataset on the database.                                                                                                          |
| `POST` | `/fiftyone/load/from_dir`  | <pre>'name': str<br>'dir': str</pre>  | Load fiftyone dataset from `dir` and saved as `name` dataset.                                                                                         |

Please check [apps/dash/app_flask.py](https://github.com/danilhendrasr/semi-automated-labeling/blob/restructure/apps/dash/app_flask.py) for more informations.
