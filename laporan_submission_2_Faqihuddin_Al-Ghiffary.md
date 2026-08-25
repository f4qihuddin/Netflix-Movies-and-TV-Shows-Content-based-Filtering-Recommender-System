# Laporan Proyek Machine Learning - Faqihuddin Al-Ghiffary

## Project Overview

Proyek yang penulis angkat adalah sistem rekomendasi film berbasis Content-based Filtering pada Netflix. Adapun latar belakang dari pemilihan topik ini adalah pada zaman yang dimana semua serba mudah seperti sekarang, tentu banyak orang ingin dapat menyelesaikan atau mendapatkan sesuatu secara instan, salah satu contohnya adalah konsumsi konten misalnya menonton televisi. Jika pengguna sedang membuka televisi kemudian membuka platform tayangan movie seperti Netflix kemudian mendapatkan jenis film yang tidak penguna tersebut sukai tentu pengguna akan sangat kesulitan mencari 1 film yang ingin ditonton dari ratusan bahkan ribuan film pada platform tersebut yang ujung-ujungnya pengguna cepat kesal dan lebih parahnya berhenti berlangganan. Hal ini tentu akan berdampak merugikan kepada perusahaan besar seperti Netflix jika sampai mereka banyak kehilangan pelanggan. Skenario terburuknya adalah pengguna beralih ke platform yang lebih memudahkan mereka mencari apa yang mereka inginkan.

Oleh karena itu, perusahaan Movie Show and Drama seperti Netflix perlu merumuskan strategi agar membuat pelanggan setia pada platform mereka dengan menawarkan kemudahan. Salah satu solusi yang bisa dilakukan adalah membuat sistem rekomendasi film yang terpersonalisasi. Salah satu teknik yang bisa diterapkan untuk membuat sistem rekomendasi film adalah Content-Based Filtering. Algoritma Content-based Filtering memainkan peran yang sangat krusial untuk menghasilkan (merekomendasikan) konten dengan faktor risiko minimal (Kumar et al., 2023). Pada penelitian serupa, dengan menerapkan Content Based Filtering, sistem rekomendasi terbukti cukup akurat untuk merekomendasikan film dengan akurasi sebesar 86,41% (Nilla & Setiawan. 2024). Oleh karena itu, proyek ini bertujuan melakukan eksperimen untuk membuktikan apakah Content-based Filtering akurat sebagai sistem rekomendasi Netflix.

**Referensi Penelitian:**

Kumar, D. P., Singh, A. K., Arepu, S. N., & Sarvasuddi, M. (2023, November). Content Based Recommendation System. In Proceedings of the Second International Conference on Emerging Trends in Engineering (ICETE 2023) (p. 462). Springer Nature.

Nilla, A., & Setiawan, E. B. (2024). Film recommendation system using content-based filtering and the convolutional neural network (CNN) classification methods. Jurnal Ilmiah Teknik Elektro Komputer Dan Informatika, 10(1), 17.


## Business Understanding

### Problem Statements

Berdasarkan latar belakang yang sudah dipaparkan sebelumnya, maka dapat dirumuskan beberapa rumusan masalah sebagai berikut:

- Apakah algoritma Content-based Filtering dapat merekomendasikan film-film sesuai genre film yang ditonton oleh pengguna?

- Bagaimana cara menghitung kesamaan antara suatu film dengan film lainnya?

### Goals

Berdasarkan rumusan masalah yang sudah dipaparkan, dapat dirumuskan tujuan-tujuan sebagai berikut:

- Melatih algoritma Content-based Filtering untuk merekomendasikan 10 film teratas yang memiliki kesamaan dengan film yang ditonton pengguna.

- Menggunakan Cosine Similiarity untuk menghitung kesamaan antara suatu film dengan film lainnya berdasarkan genre.

## Data Understanding

Untuk kasus pada proyek sistem rekomendasi film berbasis Content-based Filterting pada Netflix. Maka penulis membutuhkan dataset yang berisi daftar film yang ada di netflix yang mencakup nama serta genre dari setiap film untuk membangun sistem rekomendasi berbasis genre film.

### [Netflix TV Shows and Movies](https://www.kaggle.com/datasets/victorsoeiro/netflix-tv-shows-and-movies).

Dataset ini berisi daftar semua film di Netflix. Data ini mencakup judul, genre, deskripsi film, dan lain-lain. Penulis memilih dataset ini karena dataset ini memiliki informasi yang relevan untuk mengembangkan algortima Content-based Filtering.

### Jumlah Baris dan Kolom
Dataset ini memiliki 5850 baris dan 15 kolom yang berisi informasi setiap film seperti id, judul, genre, description, release_year, dan masih banyak lagi.

### Kondisi Data
Dataset memiliki 1 missing value, yaitu pada kolom title dan beberapa baris memiliki genre yang kosong. Oleh karena itu missing values akan dihapus.

### Variabel-Variabel pada Dataset Netflix TV Shows and Movies adalah sebagai berikut:

- id: Identifier unik untuk setiap film.

- title: Judul dari film.

- show_type: Kategori acara (TVShow/Movie).

- description: Deskripsi singkat dari film.

- release_year: Tahun rilis film.

- age_certification: Batasan usia.

- runtime: Durasi film.

- genres: Daftar genre yang dimiliki film.

- production_countries: Daftar negara yang memproduksi suatu film.

- seasons: Jumlah season pada sebuah film dengan kategori TVShow

- imdb_id: Judul id pada IMDB.

- imdb_score: Score pada IMDB.

- imdb_votes: Votes pada IMDB.

- tmdb_popularity: Popularitas pada TMDB.

- tmdb_score: Score pada TMDB.

### Exploratory Data Analysis

**1. Melihat Ringkasan Data**

Melihat ringkasan informasi tentang dataset. Dataset terdiri dari 5850 baris dengan 15 kolom. Namun penulis memfilter kolom yang digunakan sehingga menjadi 3 kolom saja yaitu id, title, dan genres. Penulis memfilter dataframe dengan memilih kolom-kolom yang relevan untuk Content-Based Filtering. Dalam kasus ini, kolom id (identifier unik untuk setiap movie), title (judul movie), dan genres (genre dari suatu movie) adalah kolom-kolom yang akan dibutuhkan, sedangkan, kolom lainnya tidak akan digunakan

**2. Memeriksa Missing Value**

Memeriksa total missing value dari setiap kolom. Setelah diperiksa, ternyata terdapat 1 missing value pada kolom title. Karena hanya berjumlah 1 missing value, maka diputuskan untuk menghapusnya.

**3. Memeriksa Nilai Duplikat**

Memeriksa baris-baris yang memiliki nilai duplikat. Setelah diperiksa, tidak ditemukan adanya nilai duplikat pada dataset.

**4. Melihat Ringkasan Statistik Deskriptif**

Melihat rigkasan statistik deskriptif dari ketiga kolom. jumlah semua kolom sudah sama setelah penghapusan missing value. id memiliki 5849 nilai unik, title memiliki 5798 nilai unik, dan genres memiliki 1726 nilai unik dan informasi lainnya. Namun ada hal yang menarik disini, film dengan judul 'Connected' muncul sebanyak 3 kali, padahal seharusnya tidak ada film yang duplikat.

**5. Memeriksa Film dengan Title yang Muncul Sebanyak 3 Kali**

Setelah dilakukan pemeriksaan, ternyata ada 3 film dengan judul 'Connected' yang berbeda genre, yang artinya ini bukan duplikasi data, melainkan film dengan tema yang berbeda dengan judul yang kebetulan sama. Namun ternyata terdapat film yang tidak memiliki genre, oleh karena itu akan dilakukan pemeriksaan lebih lanjut.

**6. Memeriksa Data yang Tidak Valid**

Setelah diperiksa lebih lanjut, ternyata terdapat cukup banyak movie yang genrenya kosong, sebelumnya tidak terdeteksi oleh fungsi .isnull() karena ada karakter [], sehingga fungsi isnull() menganggap kolom tersebut memiliki nilai meskipun nilainya tidak valid. Karena tidak memungkinkan untuk mengimputasi genre-genre 58 film dan jumlahnya tidak terlalu signifikan jika dibandingkan dengan keseluruhan dataset, maka diputuskan untuk menghapus film dengan genre yang kosong. Total dataset sekarang berjumlah 5791 baris

## Data Preparation

Pada tahap ini, data perlu ditransformasi terlebih dahulu sebelum menjadi input dari algoritma Content-based Filtering. Data yang perlu ditransformasi adalah kolom genre yang sebelumnya berisi list ['genre1', 'genre2', 'genre3'] bertipe Object menjadi representasi numerik. Hal ini dilakukan karena mesin tidak bisa memproses tipe data Object seperti contoh tersebut, maka dari itu, kolom genres harus ditransformasi ke dalam bentuk numerik.

Untuk mengatasi hal ini, penulis menerapkan teknik One-Hot Encoding menggunakan MultiLabelBinarizer, berikut tahapannya:

- Mengubah list dengan tipe objek menjadi tipe data list sungguhan

- Menerapkan MultiLabelBinarizer kepada data yang sudah diubah tersebut

- Membuat dataframe baru dari hasil encoding, kemudian menggabungkannya dengan dataframe sebelumnya untuk menggantikan kolom genres

Sekarang, kolom genres sudah digantikan dengan kolom-kolom berisi nama seluruh genre, kolom akan bernilai 1 jika film tersebut memiliki genre tersebut dan jika tidak maka kolom akan bernilai 0.

## Modeling

### Tahapan Modelling

Untuk merekomendasikan 10 film teratas, penulis menggunakan algoritma Content-based Filtering. Algoritma menerima judul film dengan tipe data string sebagai input, kemudian membandingkannya dengan seluruh data film dan mencari 10 film teratas berdasarkan kemiripannya pada Matrix Cosine Similiarity, lalu algoritma akan memberikan output berupa dataframe yang berisi 10 film rekomendasi. Berikut tahapan dari proses modelling:

**1. Menghitung Cosine Similiarity**

Pertama, kolom-kolom genre dengan format One-hot Encoding dimasukkan sebagai parameter fungsi cosine_similiarity. TF-IDF tidak perlu dilakukan disini karena data sudah berupa format One-hot Encoding dan sudah sesuai sebagai input fungsi cosine_similiarity. Fungsi tersebut, akan menghasilkan matrix Cosine Similiarity yang akan memainkan peran penting untuk melihat kemiripan suatu film dengan film lain berdasarkan score kemiripannya, jika scorenya mendekati 1 artinya dua item semakin mirip dan jika mendekati 0 artinya dua item semakin berbeda.

**2. Mendefinisikan Top-N Recommender Algoritm berbasis Content-based Filtering**

Pada tahap ini, penulis membuat sebuah fungsi yang akan menjadi algoritma rekomendasi. Fungsi ini menerima parameter movie_title (judul film), similiarity_data (matrix cosine similiarity), items serta genre_df (keduanya digunakan untuk menggabungkan hasil rekomendasi dengan dataframe awal), dan k (jumlah top-k item yang akan direkomendasikan).

Alogritma ini bekerja dengan cara melihat input judul film pada cosine similiarity matrix, kemudian mengurutkan k film yang memiliki kemiripan paling tinggi dengan input film berdasarkan score cosine similiaritynya. Setelah itu hasil top-k rekomendasi digabungkan dengan dataframe items dan genre_df untuk mengasilkan output berupa dataframe yang berisi judul film dan list genre dari setiap film tersebut.

**3. Melihat top-N Recommendation**

Setelah algoritma dibuat, algoritma perlu diuji untuk memastikan output rekomendasinya akurat. Berikut adalah hasil top-N recommendation:

- Untuk input film 'Deliverance' dengan genre ['drama', 'action', 'thriller', 'european']

![top-n rec 1](https://lh3.googleusercontent.com/d/1_TINW54B4WY0kJCT8GWzSGFUDzsT-1yH)

- Untuk input film 'Five Came Back: The Reference Films' dengan genre 'documentation'

![top-n rec 2](https://lh3.googleusercontent.com/d/1tg20MTFYQllFrs9m_Kyc2XJNGehGL5SZ)

### Kelebihan dan Kekurangan Algoritma

Algoritma Content-based Filtering yang dirancang penulis tentu memiliki kelebihan dan kekurangannya, berikut beberapa kelebihan dan kekurangan dari algoritma Content-based Filtering ini:

**1. Kelebihan**

- Algoritma ini tidak membutuhkan data pengguna lain untuk merekomendasikan film, hanya dengan berbasis genre film yang ditonton pengguna, sistem bisa memberi rekomendasi.

- Algoritma ini bisa memberi rekomendasi sesuai minat spesifik seoarang pengguna yang mungkin sangat berbeda dari kebanyakan pengguna lainnya karena sistem bisa memberi rekomendasi berbasis genre sehingga tidak perlu mempertimbangkan preferensi pengguna lain.

**2. Kekurangan**

- Karena hanya berbasis genre, sistem kemungkinan hanya memberikan rekomendasi film yang sama dengan yang sudah dilihat pengguna sebelumnya yang bisa menyebabkan film lain di luar genre tidak pernah direkomendasikan padahal mungkin terdapat kesamaan berdasarkan faktor lain disamping genrenya.

- Cold start untuk pengguna baru yang belum pernah menonton film di platform tersebut sama sekali.


## Evaluation

### Penjelasan Metrik Evaluasi
Terakhir, algoritma perlu dievaluasi untuk memastikan hasil rekomendasi yang diberikan benar-benar akurat. Untuk kasus Content-Based Filtering yang penulis angkat, karena algoritma didefinisikan secara manual, maka tidak ada library atau tools metrik evaluasi bawaan yang bisa digunakan. Oleh karena itu, penulis membuat fungsi untuk mengevaluasi precision dari algoritma secara manual. Precision disini didefinisikan sebagai rasio antara jumlah rekomendasi yang tepat dengan jumlah rekomendasi keseluruhan. Berikut rumusnya:

$Precision = \frac{hits}{total recs}$

dimana:

$hits$: Jumlah rekomendasi tepat

$total recs$: Jumlah total rekomendasi

Cara kerja fungsinya sederhana, yaitu jika terdapat setidaknya 1 kemiripan genre dengan film input, maka film rekomendasi ditandai sebagai (hits). Setelah total hits didapatkan, maka hasilnya dibagi dengan jumlah N rekomendasi sehingga menghasilkan precision.

### Kesimpulan

Berdasarkan hasil evaluasi, didapatkan precision algoritma sebesar 100% karena berhasil menebak 10 dari 10 total rekomendasi secara tepat, hal ini berhasil menjawab problem statement pertama dan menyelesaikan goals pertama. Lalu problem statement dan goals kedua juga berhasil terselesaikan dengan menggunakan Cosine Similiarity untuk menghitung kemiripan antar film.