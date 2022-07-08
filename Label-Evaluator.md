# Introduction

Label evaluator merupakan halaman untuk melakukan evaluasi dan perbaikan bounding boxes dataset. Pada halaman label evaluator, user dapat melakukan filter bounding boxes berdasarkan _**embeddings**_, _**uniqueness**_, dan _**normalized square root area**_ pada halaman Plotly Dash. Kemudian, untuk setiap bounding boxes yang telah difilter akan ditampilkan pada halaman Fiftyone. Pada halaman Fiftyone, user dapat melakukan label tagging untuk setiap bounding boxes. Bounding boxes yang telah di-label tagging dapat diperbaiki labelnya sesuai dengan yang diinginkan melalui Streamlit dan hasilnya dapat dikirimkan kembali ke CVAT.

![image](https://user-images.githubusercontent.com/56458008/177896166-1c4c0769-a8af-4a7a-8ef9-acf3e255a7d3.png)

# Usage

![image](https://user-images.githubusercontent.com/56458008/177899255-ecd8d65c-e8bb-4411-a9b9-7fa9ea1ddf07.png)

Pertama-tama, user dapat memasukkan nilai `Task Id` dan threshold NMS yand diinginkan. Kemudian, user menekan tombol `Preview Labels`, maka kemudian akan terbuka dua buah tab baru Plotly Dash dan Fiftyone.

![image](https://user-images.githubusercontent.com/56458008/177899534-1ef66e0f-7ae7-4be5-b6ad-38125a3a41c3.png)


