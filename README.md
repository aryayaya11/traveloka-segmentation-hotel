# 🏨 Data Mining Hotel Surabaya: Segmentasi & Prediksi Harga

[![Python Version](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/)
[![Scikit-Learn](https://img.shields.io/badge/scikit--learn-1.4+-orange.svg)](https://scikit-learn.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)](https://jupyter.org/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

Proyek Data Mining terpadu untuk melakukan scraping, pembersihan, segmentasi pasar (klasterisasi), dan prediksi harga menginap per malam (regresi) pada hotel-hotel di Kota Surabaya dengan menggunakan data dinamis yang diambil dari platform **Traveloka**.

---

## 📂 Struktur Repositori

Proyek ini telah disederhanakan dan dibersihkan ke dalam susunan berikut:

```bash
├── analisis_data_mining.ipynb   # Notebook utama (Preprocessing, Clustering, & Regresi)
├── data datmin mentah.xlsx      # Dataset mentah awal hasil scraping Traveloka (362 hotel)
├── data_final_datmin.csv        # Dataset bersih siap pakai (304 hotel)
├── playwright_datmin.py         # Script scraper menggunakan Playwright Async API
├── images/                      # Folder berisi visualisasi grafik performa model
│   ├── elbow_silhouette.png
│   ├── sebaran_harga_cluster.png
│   ├── feature_importance.png
│   └── actual_vs_predicted.png
└── README.md                    # Dokumentasi proyek (file ini)
```

### 🔗 Tautan Berkas Proyek:
* Notebook Utama: [analisis_data_mining.ipynb](file:///d:/2.%20Penting%20Project/Data%20Project/Data%20Mining%20Segmentation/Code/analisis_data_mining.ipynb)
* Dataset Mentah: [data datmin mentah.xlsx](file:///d:/2.%20Penting%20Project/Data%20Project/Data%20Mining%20Segmentation/Code/data%20datmin%20mentah.xlsx)
* Dataset Hasil Preprocessing: [data_final_datmin.csv](file:///d:/2.%20Penting%20Project/Data%20Project/Data%20Mining%20Segmentation/Code/data_final_datmin.csv)
* Script Scraper: [playwright_datmin.py](file:///d:/2.%20Penting%20Project/Data%20Project/Data%20Mining%20Segmentation/Code/playwright_datmin.py)
* Folder Visualisasi: [images/](file:///d:/2.%20Penting%20Project/Data%20Project/Data%20Mining%20Segmentation/Code/images)

---

## 🛠️ Alur Kerja Proyek

### 1. Pengumpulan Data (*Scraping*)
Menggunakan script [playwright_datmin.py](file:///d:/2.%20Penting%20Project/Data%20Project/Data%20Mining%20Segmentation/Code/playwright_datmin.py) berbasis **Playwright Async API** untuk mensimulasikan penjelajahan browser riil (menghindari deteksi bot). Script ini mengumpulkan nama hotel, koordinat lokasi/kecamatan, harga per malam, skor rating, jumlah review, dan jumlah bintang untuk minimal 250+ hotel di Surabaya secara *real-time*.

### 2. Pembersihan Data (*Preprocessing*)
Tahapan pembersihan data diimplementasikan pada **Bagian 1** di dalam notebook [analisis_data_mining.ipynb](file:///d:/2.%20Penting%20Project/Data%20Project/Data%20Mining%20Segmentation/Code/analisis_data_mining.ipynb):
* **Ekstraksi Teks**: Memisahkan format rating gabungan (misal: `8.6 (6K reviews)`) menjadi kolom `Rating` (float) dan `Jumlah Review` (int).
* **Penyaringan Spasial**: Membuang data hotel di wilayah perbatasan Sidoarjo (*Waru, Sedati, Gedangan, Medaeng*) untuk memfokuskan analisis hanya pada area Kota Surabaya.
* **Transformasi Geografis**: Mengubah nama Kecamatan menjadi nilai numerik representatif berupa estimasi jarak berkendara (km) ke pusat kota (**Balai Kota Surabaya**) via Google Maps.
* **Normalisasi Harga**: Menghilangkan simbol `Rp ` dan pemisah ribuan agar bertipe float.
* **Penanganan Missing Values**: Menghapus baris yang tidak memiliki informasi fasilitas (`dropna()`), menyisakan **304 data hotel bersih**.

---

## 📊 Hasil Analisis & Pemodelan

### 💡 Segmentasi Pasar (K-Means Clustering)
Klasterisasi dilakukan menggunakan algoritma **K-Means ($K=3$)** berdasarkan 5 atribut non-harga (`Jarak dari balai kota`, `Bintang Hotel`, `Rating`, `Jumlah Review`, dan `Jumlah Fasilitas`). Jumlah klaster optimal didasarkan pada evaluasi **Elbow Method** (penurunan kelengkungan inertia) dan **Silhouette Score** (tingkat kemiripan objek dalam klasternya).

#### Grafik Evaluasi K-Means (Elbow & Silhouette):
![Elbow and Silhouette Plots](images/elbow_silhouette.png)

Berdasarkan analisis klasterisasi, didapatkan sebaran harga hotel Surabaya yang bervariasi secara signifikan antar kelompok:

#### Sebaran Harga per Klaster:
![Cluster Price Boxplot](images/sebaran_harga_cluster.png)

Berdasarkan karakteristik harga masing-masing klaster, diperoleh penggolongan harga hotel Surabaya sebagai berikut:

| Kategori Kelas | Rentang Harga (Rupiah / Malam) | Karakteristik Utama |
| :--- | :--- | :--- |
| 🟢 **Murah** (Cluster 0) | Rp 182.993,25 kebawah | Jarak jauh dari pusat kota, rating standar, jumlah fasilitas minimal. Jaringan budget hotel (OYO, RedDoorz). |
| 🟡 **Menengah** (Cluster 1) | Rp 182.993,25 - Rp 285.998,50 | Lokasi strategis, fasilitas menengah, bintang 2 s.d. 3. Brand menengah (favehotel, Amaris, Neo, Ibis). |
| 🔴 **Mahal** (Cluster 2) | Rp 285.998,50 keatas | Dekat dengan pusat kota, bintang 4 s.d. 5, fasilitas mewah lengkap. Hotel premium (Sheraton, DoubleTree, JW Marriott). |

---

### 📈 Prediksi Harga Hotel (Regression)
Pemodelan regresi memprediksi harga hotel menggunakan algoritma **Gradient Boosting Regressor** dengan pembagian data *80% training* dan *20% testing*.

Untuk menghindari **Target Leakage** (kesalahan fatal menggunakan variabel target harga untuk membuat fitur), kami menerapkan rekayasa fitur bebas kebocoran:
1. **Fitur Kelas/Brand (Nama Hotel)**: Mengekstrak kelas hotel (`is_budget`, `is_midscale`, `is_premium`, `is_apartment`) berdasarkan pola kata kunci pada nama jaringan hotel.
2. **Interaksi Fitur**: Membuat rasio `fasilitas_per_bintang`, `jarak_per_bintang`, dan `review_per_fasilitas`.
3. **Normalisasi Distribusi**: Menerapkan transformasi logaritmik `np.log1p()` pada kolom review untuk menekan skewness sebaran.

#### 🎯 Performa & Evaluasi Model

Model Gradient Boosting yang dituning secara optimal (`n_estimators=250`, `learning_rate=0.05`, `max_depth=4`) terbukti memberikan akurasi prediksi tertinggi:

| Model Pemodelan | Algoritma | RMSE (Rupiah) | Akurasi ($R^2$ Score) |
| :--- | :--- | :--- | :--- |
| **Model Baseline** | Random Forest (5 Fitur Bawaan) | 149.812,98 | **55.99%** |
| **Model Teroptimasi** | Gradient Boosting (14 Fitur Hasil Tuning) | **100.719,52** | **80.11%** |

*Model Gradient Boosting berhasil memprediksi harga dengan akurasi **80.11%** secara valid tanpa kebocoran data (target leakage).*

#### 🔍 Analisis Fitur & Hasil Prediksi:
Berikut adalah visualisasi Feature Importance dan hasil perbandingan prediksi aktual vs model:

1. **Feature Importance (Kontribusi Fitur)**:
   Menunjukkan bahwa fitur interaksi hasil rekayasa (`rating_x_log_review` dan `fasilitas_x_rating`) serta variabel brand premium (`is_premium`) memberikan kontribusi terbesar terhadap prediksi harga hotel.
   
   ![Feature Importance](images/feature_importance.png)

2. **Perbandingan Harga Aktual vs Hasil Prediksi**:
   Titik-titik persebaran data pengujian (test set) berkumpul mendekati garis ideal diagonal ($y = x$), menunjukkan tingkat keakuratan model yang sangat tinggi dengan $R^2$ mencapai 80.11%.
   
   ![Actual vs Predicted](images/actual_vs_predicted.png)

---

## 🚀 Panduan Instalasi & Penggunaan

### 1. Kebutuhan Library (Prerequisites)
Pastikan Anda memiliki Python 3.11+ dan instal pustaka yang diperlukan melalui terminal:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn openpyxl
```

### 2. Cara Menjalankan
1. Buka file [analisis_data_mining.ipynb](file:///d:/2.%20Penting%20Project/Data%20Project/Data%20Mining%20Segmentation/Code/analisis_data_mining.ipynb) menggunakan VS Code atau Jupyter Notebook.
2. Pastikan file [data datmin mentah.xlsx](file:///d:/2.%20Penting%20Project/Data%20Project/Data%20Mining%20Segmentation/Code/data%20datmin%20mentah.xlsx) berada pada direktori yang sama.
3. Klik **Run All** pada notebook untuk menjalankan seluruh tahapan preprocessing, klasterisasi, visualisasi, dan pemodelan regresi.
