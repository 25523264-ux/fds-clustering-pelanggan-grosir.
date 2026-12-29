# fds-clustering-pelanggan-grosir.
Tugas Proyek: Segmentasi Data dengan Clustering

# Segmentasi Pelanggan Grosir dengan Clustering

Tugas Proyek mata kuliah Fundamental Data Science: membangun dan membandingkan model clustering untuk mengelompokkan pelanggan distributor grosir berdasarkan pola belanja tahunan.

## Anggota Kelompok

| Nama | NIM | Peran | Tugas |
|---|---|---|---|
| Fina Nailatul Izzah | 25523264 | Ketua | Koordinasi, preprocessing, repository GitHub |
| Endah Ayu Inten Sari | 25523254 | Anggota | EDA dan visualisasi |
| Chelsy Alfaddhillah | 25523272 | Anggota | Pemodelan dan evaluasi |
| Aqila Sabrina | 25523097 | Anggota | Profil cluster, analisis, kesimpulan |

## Dataset

[Wholesale Customers (UCI Machine Learning Repository)](https://archive.ics.uci.edu/dataset/292/wholesale+customers): 440 baris, 8 kolom. Enam fitur dipakai: Fresh, Milk, Grocery, Frozen, Detergents_Paper, dan Delicatessen.

## Metode

1. Pemeriksaan nilai hilang dan duplikat.
2. Transformasi `log1p` dan `StandardScaler`.
3. Exploratory Data Analysis.
4. Pemodelan K-Means dan Hierarchical Clustering (ward).
5. Evaluasi dengan silhouette score dan Davies-Bouldin Index.

## Hasil

| Model | Jumlah cluster | Silhouette | Davies-Bouldin |
|---|---|---|---|
| **K-Means** | 2 | 0,290 | 1,352 |
| Hierarchical (ward) | 2 | 0,258 | 1,600 |

Model terbaik adalah K-Means dengan dua segmen:

- **Pembeli Kebutuhan Toko** (188 pelanggan): belanja Grocery, Milk, dan Detergents_Paper tinggi.
- **Pembeli Segar & Beku** (252 pelanggan): belanja Fresh dan Frozen lebih tinggi.
