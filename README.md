<div align="center">

# 📊 Superstore Sales Analysis & RFM Segmentation

Analisis data transaksi ritel *end-to-end* untuk mengidentifikasi tren penjualan, performa kategori produk, serta segmentasi pelanggan menggunakan **RFM Analysis** dan **K-Means Clustering**.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge)
![Google Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)

</div>

---

## 📌 Ringkasan Proyek

| Komponen | Detail |
| :--- | :--- |
| **Dataset** | Superstore Sales Dataset (Kaggle — Rohit Sahoo) |
| **Ukuran Data** | 9.800 baris · 18 kolom transaksi ritel global (4 tahun) |
| **Fokus Analisis** | Data Cleaning, EDA, Visualisasi Tren, & RFM Customer Segmentation |
| **Metode ML** | Unsupervised Learning — K-Means Clustering (`StandardScaler`, `k=4`) |

---

## 🔍 Temuan Utama (EDA)

<div align="center">
  <img src="images/eda_superstore.png" alt="EDA Superstore Sales" width="100%" />
</div>

- **Pola Musiman:** Penjualan cenderung melandai di awal tahun dan melonjak tajam menjelang akhir tahun (puncak tertinggi di atas `110.000` pada akhir 2018).
- **Kategori & Sub-Kategori:** **Technology** menjadi penyumbang omzet terbesar, diikuti *Furniture* dan *Office Supplies*. Di level produk, **Phones** dan **Chairs** jauh memimpin penjualan.
- **Performa Wilayah:** Region **West** dan **East** mendominasi total transaksi dibandingkan *Central* dan *South*.
- **Operasional Pengiriman:** **Standard Class** memiliki rata-rata waktu kirim paling lama dibandingkan *First Class*, *Second Class*, dan *Same Day*.

---

## 🎯 Segmentasi Pelanggan (RFM + K-Means)

<div align="center">
  <img src="images/rfm_clusters.png" alt="RFM K-Means Clustering" width="80%" />
</div>

| Cluster | Segmen Bisnis | Estimasi Pelanggan | Rata-rata Recency | Rata-rata Frequency | Rata-rata Monetary |
| :---: | :--- | :---: | :---: | :---: | :---: |
| **3** | 🟡 **Champions / VIP** | ~68 | ~120 hari | ~8.2x | ~9.256 |
| **0** | 🟣 **Loyal Active** | ~275 | ~71 hari | ~8.5x | ~3.226 |
| **2** | 🟢 **Regular / Potential** | ~347 | ~103 hari | ~4.7x | ~1.712 |
| **1** | 🔵 **Hibernating / At Risk** | ~99 | ~556 hari | ~3.6x | ~1.485 |

---

## 💡 Rekomendasi Bisnis

1. **Pertahankan Segmen *Champions*** — Berikan program loyalitas eksklusif atau *early access* produk baru untuk menjaga retensi pelanggan bernilai tinggi.
2. **Tingkatkan Nilai Keranjang (*Upselling & Bundling*)** — Fokuskan promo *bundling* pada sub-kategori unggulan (**Phones** dan **Chairs**) untuk mendorong segmen **Loyal Active** dan **Regular** naik kelas.
3. **Aktifkan Kembali Segmen *Hibernating*** — Kirim kampanye *win-back* berupa diskon khusus pelanggan lama agar mereka kembali bertransaksi.

---

## 📂 Struktur Repositori

```text
superstore-sales-rfm-segmentation/
├── data/
│   └── train.csv
├── images/
│   ├── eda_superstore.png
│   └── rfm_clusters.png
├── notebooks/
│   └── superstore_sales_rfm_segmentation.ipynb
└── README.md


AUTHOR
Raihan Dwi Yanuar