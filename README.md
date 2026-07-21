# Prediksi Customer Churn pada Perusahaan E-Commerce

**Capstone Project Module 2 (Machine Learning)**
Disusun oleh **Aulia Kukuh Saputra**

---

## Project Introduction

Sebuah perusahaan e-commerce kehilangan sekitar 17% pelanggannya (**churn**), padahal riset industri menunjukkan biaya mengakuisisi pelanggan baru **5 sampai 25 kali lebih mahal** daripada mempertahankan pelanggan yang sudah ada (Harvard Business Review). Selama ini program retensi seperti voucher dan cashback dijalankan **pukul rata ke semua pelanggan**, sehingga biaya membengkak sementara pelanggan yang benar-benar berisiko justru bisa lolos dari radar.

Project ini membangun **model klasifikasi machine learning** yang memprediksi probabilitas churn setiap pelanggan, agar tim **Retention/CRM** dapat memfokuskan kampanye retensi hanya kepada pelanggan berisiko sehingga lebih murah dan lebih tepat sasaran. Selain itu, project ini juga mengungkap **faktor-faktor pendorong churn** sebagai masukan perbaikan layanan.

### Dataset

Dataset yang digunakan adalah `data_ecommerce_customer_churn.csv`, berisi 3.941 baris data historis pelanggan dengan 10 fitur profil dan perilaku ditambah target `Churn`. Fitur tersebut meliputi `Tenure`, `WarehouseToHome`, `NumberOfDeviceRegistered`, `PreferedOrderCat`, `SatisfactionScore`, `MaritalStatus`, `NumberOfAddress`, `Complain`, `DaySinceLastOrder`, dan `CashbackAmount`.

### Pendekatan

1. **Data cleaning yang beralasan.** Meliputi penggabungan kategori ganda `Mobile` ke dalam `Mobile Phone`, penghapusan 672 baris duplikat, dan analisis pola missing value yang terbukti tidak acak (MNAR) sehingga ditangani dengan imputasi median ditambah *missing indicator* di dalam pipeline agar bebas dari data leakage.
2. **Metrik dipilih dari konsekuensi bisnis.** Kehilangan pelanggan tanpa terdeteksi (False Negative, sekitar \$50) jauh lebih mahal daripada voucher salah sasaran (False Positive, sekitar \$10), sehingga metrik utama yang digunakan adalah **F2-score**, yang memprioritaskan recall tanpa mengabaikan precision.
3. **Benchmarking 7 algoritma** mulai dari Logistic Regression sampai LightGBM dengan Stratified 5-Fold Cross Validation, perbandingan 9 skenario penanganan *class imbalance*, **hyperparameter tuning** menggunakan RandomizedSearchCV sebanyak 50 kombinasi, dan **penyetelan threshold keputusan** berbasis probabilitas out-of-fold.

### Model Final dan Hasil

Model final adalah **LightGBM** dengan `class_weight='balanced'`, hyperparameter hasil tuning, dan threshold 0,45, dirangkai dalam satu pipeline utuh bersama seluruh preprocessing.

| Metrik (test set) | Nilai |
|---|---|
| **Recall (kelas churn)** | **0,92** (sekitar 9 dari 10 churner terdeteksi) |
| F2-score | 0,81 |
| Precision (kelas churn) | 0,56 |
| ROC-AUC | 0,95 |

Berdasarkan simulasi biaya pada test set, kampanye retensi berbasis model **menghemat sekitar 59 sampai 67% biaya** dibanding skenario tanpa model, baik kampanye pukul rata maupun tanpa program sama sekali.

Faktor pendorong churn yang paling kuat adalah **tenure rendah (pelanggan baru), cashback rendah, adanya komplain, kategori belanja Mobile Phone, dan status Single**.

---

## Struktur Repository

| File | Deskripsi |
|---|---|
| `Capstone_Module2_Ecommerce_Churn_AuliaKukuhSaputra.ipynb` | Dokumentasi lengkap pengerjaan project mulai dari business problem, data cleaning, modeling, evaluasi, hingga kesimpulan, lengkap dengan output dan visualisasi |
| `model_churn_ecommerce.sav` | Model final yang disimpan melalui pickle (pipeline preprocessing, LightGBM, dan threshold) |
| `data_ecommerce_customer_churn.csv` | Dataset yang digunakan |
| `README.md` | Dokumen ini |