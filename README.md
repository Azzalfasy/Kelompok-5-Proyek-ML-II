
# Segmentasi Profil Fisiologis Maternal Menggunakan Clustering dan PCA

## Deskripsi Proyek

Proyek ini bertujuan mengidentifikasi kelompok observasi berdasarkan kemiripan kombinasi indikator fisiologis maternal menggunakan pendekatan *unsupervised learning*. Analisis dilakukan pada **Maternal Health Risk Dataset** dengan menerapkan beberapa metode clustering untuk memperoleh dan mengevaluasi struktur kelompok yang terbentuk.

Penelitian menggunakan lima indikator, yaitu usia (*Age*), *Mean Arterial Pressure* (MAP), kadar gula darah (BS), suhu tubuh (*BodyTemp*), dan denyut jantung (*HeartRate*). Atribut `RiskLevel` tidak digunakan dalam proses clustering karena penelitian berfokus pada pengelompokan berdasarkan karakteristik numerik, bukan klasifikasi risiko.

## Tujuan

1. Mengidentifikasi kelompok observasi berdasarkan kemiripan indikator fisiologis maternal.
2. Membandingkan hasil pengelompokan dari beberapa konfigurasi metode clustering.
3. Menganalisis karakteristik masing-masing cluster.
4. Mengevaluasi kualitas internal dan stabilitas hasil clustering.

## Dataset

Dataset yang digunakan adalah [Maternal Health Risk Dataset](https://doi.org/10.24432/C5DP5D) dari UCI Machine Learning Repository.

- Jumlah observasi dalam file eksperimen: 1.014.
- Jumlah atribut asli: 6.
- Jumlah fitur yang digunakan dalam clustering: 5.
- Domain: Kesehatan maternal.
- Lisensi: CC BY 4.0.

### Fitur yang Digunakan

| Fitur | Keterangan |
|---|---|
| Age | Usia ibu |
| MAP | Mean Arterial Pressure |
| BS | Kadar gula darah |
| BodyTemp | Suhu tubuh |
| HeartRate | Denyut jantung |

Fitur MAP dibentuk melalui rekayasa fitur dari tekanan darah sistolik dan diastolik menggunakan rumus:

\[
MAP = \frac{SBP + 2(DBP)}{3}
\]

Suhu tubuh dikonversi dari Fahrenheit ke Celsius untuk penyajian profil cluster.

## Metodologi

Tahapan analisis yang dilakukan meliputi:

1. **Data Understanding dan EDA** – memahami karakteristik dataset melalui statistik deskriptif dan visualisasi.
2. **Preprocessing** – pemeriksaan data, pembentukan fitur MAP, pemilihan fitur, dan standardisasi menggunakan StandardScaler.
3. **Dimensionality Reduction** – menerapkan Principal Component Analysis (PCA) untuk mereduksi lima fitur menjadi tiga komponen utama dengan variansi kumulatif sebesar 79,36%.
4. **Clustering** – menerapkan tiga konfigurasi metode:
   - K-Means tanpa PCA.
   - K-Means++ dengan PCA.
   - Agglomerative Hierarchical Clustering (AHC) dengan PCA.
5. **Internal Evaluation** – mengevaluasi hasil clustering menggunakan Silhouette Score, Davies-Bouldin Index, dan Calinski-Harabasz Index.
6. **Cluster Profiling** – menganalisis karakteristik setiap kelompok berdasarkan nilai rata-rata fitur.
7. **Stability Evaluation** – mengevaluasi stabilitas model akhir menggunakan Adjusted Rand Index (ARI) melalui 100 iterasi subsampling.

## Hasil Utama

Berdasarkan evaluasi terhadap tiga konfigurasi clustering, K-Means++ dengan PCA menghasilkan nilai terbaik pada ketiga metrik evaluasi internal.

| Metrik | K-Means++ dengan PCA |
|---|---:|
| Silhouette Score | 0,4396 |
| Davies-Bouldin Index | 0,8957 |
| Calinski-Harabasz Index | 699,8715 |
| Mean ARI | 0,9808 |
| Std ARI | 0,0162 |

Model akhir menghasilkan tiga cluster dengan karakteristik sebagai berikut:

- **Cluster 0:** 627 observasi (61,83%), memiliki rata-rata kadar gula darah dan denyut jantung terendah.
- **Cluster 1:** 206 observasi (20,32%), memiliki rata-rata usia, MAP, kadar gula darah, dan denyut jantung tertinggi.
- **Cluster 2:** 181 observasi (17,85%), memiliki rata-rata suhu tubuh tertinggi serta usia dan MAP terendah.

## Instalasi dan Cara Menjalankan

### 1. Clone Repository

```bash
git clone <URL_REPOSITORY>
cd <NAMA_REPOSITORY>
```

### 2. Buat Virtual Environment (Opsional)

```bash
python -m venv venv
```

Aktifkan environment:
Windows:
```bash
venv\Scripts\activate
```

Linux/macOS:
```bash
source venv/bin/activate
```

### 3. Instal Dependensi

```bash
pip install -r requirements.txt
```

### 4. Siapkan Dataset

Unduh dataset dari [UCI Machine Learning Repository](https://doi.org/10.24432/C5DP5D), kemudian tempatkan file CSV pada folder `data/` sesuai dengan lokasi yang digunakan dalam notebook.

### 5. Jalankan Notebook

Buka folder `notebooks/`, kemudian jalankan `clustering_analysis.ipynb` menggunakan Jupyter Notebook, JupyterLab, atau Google Colab.

## Batasan Penggunaan

Proyek ini bersifat eksploratif dan ditujukan untuk kepentingan akademik. Hasil clustering menggambarkan kemiripan karakteristik antarobservasi berdasarkan fitur yang digunakan, bukan kategori risiko kesehatan maternal atau diagnosis klinis. Model belum melalui validasi eksternal maupun validasi klinis sehingga tidak dapat digunakan sebagai dasar pengambilan keputusan medis.

## Referensi

Ahmed, M. (2020). *Maternal Health Risk* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5DP5D.
