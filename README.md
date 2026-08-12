# Deteksi Anomali Jaringan Berbasis Context-Aware dengan Studi Ablasi Fitur Konteks

Paket kode dan data pendukung Tugas Akhir Program Studi Sarjana Informatika, Fakultas Informatika, Universitas Telkom.

Penelitian ini menguji kontribusi fitur konteks (keluarga fitur koneksi `ct_`) terhadap deteksi anomali jaringan pada dataset UNSW-NB15, melalui studi ablasi yang membandingkan dua skenario yang identik kecuali keberadaan blok fitur konteks, menggunakan tiga model berbasis pohon.

## Identitas

Nama: Farizsyach Razif Januar
NIM: 1301220439
Pembimbing: Dr. Fazmah Arif Yulianto, S.T., M.T.
Program Studi: Sarjana Informatika, Fakultas Informatika, Universitas Telkom
Tahun: 2026

## Struktur Folder

```
paket_ta/
├── README.md                 Berkas ini
├── requirements.txt          Daftar pustaka Python yang dibutuhkan
├── source_code/
│   ├── UNSW_NB15_Context_Aware_Experiment_rev3.ipynb   Notebook eksperimen utama
│   ├── results_df.csv        Hasil metrik akhir tiap model dan skenario
│   └── kfold_df.csv          Hasil validasi silang lima lipatan tiap model
└── dataset/
    ├── NUSW-NB15_features.csv     Deskripsi fitur (disertakan)
    └── README_DATASET.md          Petunjuk unduh berkas data mentah
```

## Ringkasan Metodologi

1. Konsolidasi empat berkas UNSW-NB15 menjadi satu himpunan data (sekitar 2,54 juta rekaman).
2. Pembersihan: pengisian nilai hilang, penghapusan duplikat, dan pembuangan fitur identitas untuk mencegah kebocoran data. Tersisa sekitar 2,06 juta rekaman.
3. Pemisahan fitur menjadi blok base dan blok konteks (dua belas fitur: sepuluh fitur `ct_`, `is_sm_ips_ports`, dan `is_busy_hour`).
4. Studi ablasi: membandingkan Skenario A (tanpa konteks) dan Skenario B (dengan konteks) menggunakan Decision Tree, Random Forest, dan XGBoost.
5. Verifikasi konsistensi melalui stratified 5-fold cross-validation.
6. Interpretasi melalui feature importance bawaan XGBoost berbasis gain dan analisis SHAP.

## Dataset

Dataset UNSW-NB15 tidak disertakan dalam repositori ini karena berukuran besar (sekitar 560 MB, melebihi batas berkas GitHub). Unduh dari sumber resmi UNSW Canberra, Cyber Range Lab:

https://research.unsw.edu.au/projects/unsw-nb15-dataset

Ambil berkas CSV berikut lalu letakkan di folder `dataset/`:

- `UNSW-NB15_1.csv`
- `UNSW-NB15_2.csv`
- `UNSW-NB15_3.csv`
- `UNSW-NB15_4.csv`

Berkas deskripsi fitur `NUSW-NB15_features.csv` sudah tersedia di folder `dataset/` sebagai referensi kolom. Keempat berkas data tidak memiliki baris header; nama kolom diambil dari berkas fitur tersebut. Lihat `dataset/README_DATASET.md` untuk detail.

### Menjalankan di Google Colab (dataset dari Google Drive)

1. Unggah keempat berkas CSV dataset dan `NUSW-NB15_features.csv` ke Google Drive Anda pada folder:
   ```
   MyDrive/TA/UNSW_NB15/
   ```
2. Buka notebook di Colab, lalu jalankan sel pemuatan data. Saat diminta, izinkan Colab mengakses Google Drive.
3. Bila Anda memakai lokasi lain di Drive, ubah nilai variabel `DRIVE_SUBPATH` pada sel tersebut.

### Menjalankan secara lokal

Saat tidak berada di Colab, notebook otomatis membaca dataset dari folder `dataset` pada repositori ini melalui variabel `LOCAL_DIR`. Bila struktur folder berbeda, sesuaikan `LOCAL_DIR` pada sel pemuatan data.

## Cara Menjalankan

Notebook dirancang untuk dijalankan pada lingkungan yang menyediakan pustaka ilmiah Python standar.

1. Siapkan lingkungan Python (disarankan versi 3.10 atau lebih baru).
2. Pasang dependensi:
   ```
   pip install -r requirements.txt
   ```
3. Unduh dataset UNSW-NB15 dari sumber resmi (lihat bagian Dataset), lalu letakkan di folder `dataset/` atau unggah ke Google Drive untuk Colab.
4. Buka `source_code/UNSW_NB15_Context_Aware_Experiment_rev3.ipynb`.
5. Jalankan seluruh sel secara berurutan dari atas ke bawah. Path dataset sudah otomatis: dari Google Drive bila di Colab, atau dari folder `dataset` bila lokal.

Notebook awalnya dikembangkan pada Google Colab, sehingga terdapat beberapa sel yang berkaitan dengan pemasangan dataset di Colab. Jika dijalankan secara lokal, sel-sel tersebut dapat dilewati dan path diarahkan langsung ke folder `dataset/`.

## Berkas Hasil

Dua berkas CSV pada folder `source_code/` merupakan keluaran eksperimen yang sudah jadi, sehingga hasil utama dapat diperiksa tanpa menjalankan ulang seluruh pipeline:

- `results_df.csv`: metrik akhir (antara lain F1-score, precision, recall) untuk tiap model pada Skenario A dan B.
- `kfold_df.csv`: hasil F1-score per lipatan pada validasi silang lima lipatan untuk ketiga model.

## Catatan Reproduktibilitas

Penyetelan hiperparameter dan validasi silang dilakukan hanya pada data latih untuk menghindari kebocoran informasi ke data uji. Penanganan ketidakseimbangan kelas dilakukan melalui pembobotan kelas. Angka hasil pada laporan mengikuti konfigurasi akhir dua belas fitur konteks sebagaimana tercermin pada kedua berkas CSV hasil.
