
# MODEL CARD

## Segmentasi Profil Fisiologis Maternal Berdasarkan Kemiripan Indikator Kesehatan Menggunakan Metode Clustering dan PCA

### 1. Informasi Model

- **Jenis model:** Unsupervised Learning – Clustering
- **Algoritma utama:** K-Means++ dengan Principal Component Analysis (PCA)
- **Metode pembanding:** K-Means tanpa PCA dan Agglomerative Hierarchical Clustering (AHC) dengan PCA
- **Jumlah cluster:** 3
- **Tujuan:** Mengidentifikasi kelompok observasi berdasarkan kemiripan kombinasi indikator fisiologis maternal.
- **Status:** Model eksperimental untuk analisis eksploratif.

### 2. Intended Use

Model dikembangkan untuk mengeksplorasi variasi profil fisiologis maternal berdasarkan lima indikator, yaitu usia, Mean Arterial Pressure (MAP), kadar gula darah, suhu tubuh, dan denyut jantung. Hasil pengelompokan ditujukan untuk analisis pola dan karakteristik data, bukan untuk diagnosis medis maupun penentuan kategori risiko kehamilan.

### 3. Data dan Pengembangan Model

Model menggunakan 1.014 observasi dari *Maternal Health Risk Dataset*. Lima fitur yang digunakan adalah Age, MAP, BS, BodyTemp, dan HeartRate. Fitur MAP diperoleh melalui rekayasa fitur dari tekanan darah sistolik dan diastolik. Seluruh fitur distandardisasi menggunakan StandardScaler, kemudian direduksi menjadi tiga komponen utama melalui PCA dengan variansi kumulatif sebesar 79,36%. Selanjutnya, K-Means++ diterapkan dengan jumlah cluster sebanyak tiga.

### 4. Hasil Evaluasi

Evaluasi internal model menghasilkan nilai *Silhouette Score* sebesar 0,4396, *Davies-Bouldin Index* sebesar 0,8957, dan *Calinski-Harabasz Index* sebesar 699,8715. Sementara itu, evaluasi stabilitas melalui 100 iterasi *subsampling* dengan pengambilan 80% observasi tanpa pengembalian memperoleh rata-rata *Adjusted Rand Index* (ARI) sebesar 0,9808 dan simpangan baku sebesar 0,0162. Berdasarkan perbandingan tiga konfigurasi clustering yang diuji, K-Means++ dengan PCA memperoleh hasil terbaik pada ketiga metrik evaluasi internal.

### 5. Ringkasan Profil Cluster

- **Cluster 0:** 627 observasi (61,83%); memiliki rata-rata kadar gula darah dan denyut jantung terendah.
- **Cluster 1:** 206 observasi (20,32%); memiliki rata-rata usia, MAP, kadar gula darah, dan denyut jantung tertinggi.
- **Cluster 2:** 181 observasi (17,85%); memiliki rata-rata suhu tubuh tertinggi serta usia dan MAP terendah.

### 6. Keterbatasan dan Risiko Penggunaan

Model hanya menggunakan lima indikator fisiologis dan belum mempertimbangkan informasi usia kehamilan, kondisi penyerta, waktu pengukuran, maupun identitas individu. Evaluasi yang dilakukan terbatas pada metrik internal dan stabilitas melalui *subsampling*, tanpa validasi eksternal atau validasi klinis. Oleh karena itu, hasil cluster tidak dapat ditafsirkan sebagai kategori risiko kesehatan maternal dan tidak boleh digunakan sebagai dasar diagnosis maupun pengambilan keputusan medis.





# DATASHEET FOR DATASET

## Maternal Health Risk Dataset

### 1. Informasi Dataset

- **Nama dataset:** Maternal Health Risk
- **Sumber:** UCI Machine Learning Repository
- **Pembuat:** Marzia Ahmed (2020)
- **DOI:** [https://doi.org/10.24432/C5DP5D](https://doi.org/10.24432/C5DP5D)
- **Lisensi:** CC BY 4.0
- **Domain:** Kesehatan maternal

### 2. Motivasi dan Tujuan Penggunaan

Dataset ini menyediakan informasi mengenai indikator fisiologis yang berkaitan dengan kondisi kesehatan maternal. Dalam penelitian ini, dataset digunakan untuk mengeksplorasi kemiripan karakteristik antarobservasi melalui pendekatan *clustering*. Penggunaannya dibatasi untuk kepentingan analisis akademik dan eksploratif, bukan untuk diagnosis atau penilaian risiko klinis.

### 3. Komposisi Data

File eksperimen terdiri atas 1.014 observasi dengan enam atribut numerik:

| Atribut | Keterangan |
|---|---|
| Age | Usia ibu |
| SystolicBP | Tekanan darah sistolik |
| DiastolicBP | Tekanan darah diastolik |
| BS | Kadar gula darah |
| BodyTemp | Suhu tubuh dalam Fahrenheit |
| HeartRate | Denyut jantung |

Setiap baris diperlakukan sebagai satu observasi pengukuran. Namun, tidak tersedia informasi identitas individu untuk memastikan apakah setiap observasi berasal dari individu yang berbeda. Dokumentasi UCI mencantumkan 1.013 observasi, sedangkan file yang digunakan dalam eksperimen memuat 1.014 observasi.

### 4. Pengumpulan Data

Berdasarkan dokumentasi sumber, data dikumpulkan dari rumah sakit, klinik komunitas, dan fasilitas kesehatan maternal di wilayah pedesaan Bangladesh. Dataset memuat indikator fisiologis yang berkaitan dengan kondisi ibu hamil. Informasi lebih rinci mengenai waktu pengukuran, usia kehamilan, dan identitas individu tidak tersedia dalam file yang digunakan.

### 5. Pengolahan Data

Pemeriksaan awal menunjukkan tidak terdapat nilai hilang pada file eksperimen. Tahapan pengolahan data yang dilakukan meliputi:

1. Pembentukan fitur Mean Arterial Pressure (MAP) dari tekanan darah sistolik dan diastolik menggunakan rumus:

   \[
   MAP = \frac{SBP + 2(DBP)}{3}
   \]

2. Penggunaan lima fitur akhir, yaitu Age, MAP, BS, BodyTemp, dan HeartRate. Fitur SystolicBP dan DiastolicBP tidak digunakan secara terpisah setelah pembentukan MAP.
3. Pengeluaran atribut RiskLevel dari proses clustering.
4. Standardisasi fitur menggunakan StandardScaler.
5. Konversi suhu tubuh dari Fahrenheit ke Celsius untuk penyajian profil cluster.

Pemeriksaan duplikasi, pencilan, dan kewajaran nilai fisiologis belum dilakukan secara sistematis.

### 6. Keterbatasan dan Pertimbangan Penggunaan

Dataset tidak menyediakan informasi usia kehamilan, kondisi penyerta, waktu pengukuran, maupun identitas individu. Selain itu, data berasal dari fasilitas kesehatan di Bangladesh sehingga karakteristiknya belum tentu mewakili populasi atau fasilitas kesehatan di wilayah lain. Pembentukan MAP juga menyederhanakan informasi tekanan darah sistolik dan diastolik menjadi satu indikator. Oleh karena itu, penggunaan dataset dan hasil analisis perlu mempertimbangkan keterbatasan informasi yang tersedia. 

