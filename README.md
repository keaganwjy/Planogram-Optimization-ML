# Optimisasi Penataan Produk Ritel Berbasis Machine Learning Melalui Pendekatan Hybrid Planogram Optimization


## Masalah Bisnis

Ruang rak terbatas. Dari **335 produk** (18 kategori), hanya **35** yang bisa dipajang di 5 rak × 7 slot. Produk mana yang dipilih, dan di mana posisinya?

## Metodologi

| Tahap | Metode | Fungsi |
|---|---|---|
| Demand forecasting | HistGradientBoosting | Memprediksi permintaan 4 minggu ke depan |
| Market basket analysis | Apriori | Menemukan produk yang dibeli bersamaan |
| Clustering | K-Means | Mengelompokkan pola penjualan |
| Seleksi produk | Hybrid scoring | Frekuensi 30%, forecast 35%, asosiasi 20%, proyeksi pendapatan 15% |
| Penataan rak | Simulated Annealing | Mendekatkan produk yang saling berasosiasi |

Data: 116.673 baris transaksi simulasi (Januari 2023 - Juni 2026).

## Hasil

- Planogram berisi **35 produk berbeda** di 35 slot
- Error forecasting (WAPE) **50,06%**, sedikit lebih baik dari baseline 52,68%
- Skor kedekatan produk (*adjacency*) naik **82,15%** dari susunan awal

> Skor adjacency adalah metrik internal model, bukan bukti kenaikan penjualan.

## Pengembangan Selanjutnya

Menambahkan data stok, margin, dan traffic pengunjung, lalu menguji planogram langsung di toko.

## Struktur Repository

- `datasets/`: dataset yang digunakan untuk melatih model planogram
- `notebooks/`: kode analisis
- `outputs/`: hasil scoring dan gambar planogram

**Tools:** Python, Pandas, NumPy, scikit-learn, mlxtend.

## Tim "Katanya Apa Aja Namanya"

Felicia Chelsey Hadi · Keagan Wijaya · Juan Fellix's
