Semi automated Labelling adalah proyek intern MBKM Batch 2 sebagai solusi untuk 
memudahkan proses anotasi dataset dengan mengotomasi sebagian pekerjannya, prakiraan awal
solusi ini dapat membuat proses anotasi dataset menjadi 3-5x lebih cepat daripada 
manual labelling. 

![image](https://user-images.githubusercontent.com/45989466/174936978-0433f703-67f9-4a0e-b27a-b51c10241cae.png)

Platform ini kita bangun untuk memudahkan proses anotasi sampai proses version control after anotasi dan terdapat beberapa tahap quality control guna meningkatkan kualitas dari dataset.

Selain itu, kami juga membuat beberapa fitur penunjang seperti:
1. Control Panel memudahkan user untuk memulai menjalakan platofrm
2. Model registry untuk menginput berbagai macam model yang diinginkan.
3. Model deployment untuk mempermudah model deployment agar bisa menjalankan model di CVAT.
4. Dataset Splitter untuk memecah data menjadi bagian-bagian kecil.
5. Dataset Quality mengecek quality dari dataset dengan memperadingkan dengan data ground-truth
6. Proses automatic anotasi di CVAT bisa dijalankan secara batch juga interactive.
7. Dataset versioning untuk melakukan versioning dataset hasil anotasi.
8. Label Evaluator untuk melakukan recheck hasil anotasi.

Semua fitur penunjang tersebut kami bangun diatas platform website dengan bantuan aplikasi pihak ketiga yaitu streamlit.