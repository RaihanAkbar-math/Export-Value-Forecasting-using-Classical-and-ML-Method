# Export Value Forecasting using Classical and ML Method
Comparison Method of SARIMA, Holt-Winters and NARNN

# From Traditional to Neural: Comparative Forecasting of Indonesian Export Value

Repository ini memuat kode, data, dan hasil eksperimen dari penelitian mengenai perbandingan metode statistik tradisional dan *neural networks* untuk memprediksi nilai ekspor Indonesia.

Studi ini mengevaluasi kinerja empat metode peramalan: **SARIMA**, **Holt-Winters**, **LSTM (Long Short-Term Memory)**, dan **NARNN (Nonlinear Autoregressive Neural Network)**.

## 📄 Abstrak

Peramalan nilai ekspor sangat krusial bagi strategi kebijakan ekonomi negara. Penelitian ini membandingkan akurasi metode statistik klasik dengan metode *machine learning* modern untuk menangkap pola data ekspor yang kompleks dan fluktuatif.

Hasil penelitian menunjukkan bahwa metode **NARNN** (dengan 9 *feedback delays* dan 21 *hidden neurons*) mengungguli metode lainnya berdasarkan evaluasi MAPE pada data pengujian.

## 👥 Penulis

* **Akbar R.** - *Universiti Teknologi Malaysia / IPB University*
* **[Nama Penulis 2]** - *[Afiliasi]*
* **[Nama Penulis 3]** - *[Afiliasi]*

## 📊 Dataset

Data yang digunakan adalah data runtun waktu bulanan nilai ekspor Indonesia.

* **Objek:** Nilai Ekspor Indonesia (Bulanan)
* **Periode Data:** Januari 2013 – Juni 2025
* **Pembagian Data:**
    * *Training:* Januari 2013 – Desember 2022
    * *Testing:* Januari 2023 – Juni 2025

## 🛠️ Metodologi

Penelitian ini membandingkan empat pendekatan:

1.  **SARIMA (Seasonal ARIMA)**
    * Metode statistik klasik untuk data musiman.
2.  **Holt-Winters (Exponential Smoothing)**
    * Metode pemulusan eksponensial yang mempertimbangkan level, tren, dan musiman.
3.  **LSTM (Long Short-Term Memory)**
    * Jenis *Recurrent Neural Network* (RNN) yang efektif untuk menangkap ketergantungan jangka panjang (Deep Learning).
4.  **NARNN (Nonlinear Autoregressive Neural Network)**
    * Jaringan saraf tiruan yang menggunakan nilai masa lalu sebagai input untuk prediksi masa depan.
    * **Konfigurasi Terbaik:** 9 Feedback Delays, 21 Hidden Neurons.

## 📈 Hasil Evaluasi

Kinerja model diukur menggunakan **MAPE (Mean Absolute Percentage Error)** pada data *testing* (Jan 2023 - Jun 2025).

| Model | Kategori | Performa |
| :--- | :--- | :--- |
| **SARIMA** | Statistik Klasik | - |
| **Holt-Winters** | Statistik Klasik | Baik (Akurat & Efisien) |
| **LSTM** | Deep Learning | - |
| **NARNN** | Neural Network | **Terbaik (Lowest MAPE)** |

> **Kesimpulan:** NARNN terbukti paling unggul dalam menangkap pola nonlinear dan kompleks pada data ekspor Indonesia dibandingkan metode lainnya.

## 💻 Instalasi & Penggunaan

Proyek ini kemungkinan melibatkan beberapa lingkungan pemrograman (*multi-environment*) seperti Python/MATLAB dan R.

### Prasyarat
* **Python** (untuk LSTM): `tensorflow`, `keras`, `pandas`, `numpy`, `scikit-learn`
* **MATLAB** (untuk NARNN): Neural Network Toolbox
* **R** (untuk SARIMA & Holt-Winters): `forecast`, `tseries`

### Cara Menjalankan
1.  **Clone repository:**
    ```bash
    git clone [https://github.com/username-anda/export-forecasting-comparison.git](https://github.com/username-anda/export-forecasting-comparison.git)
    ```
2.  **Persiapan Data:** Pastikan file dataset tersedia di folder `data/`.
3.  **Running Model:**
    * Jalankan script R untuk model statistik.
    * Jalankan notebook Python/MATLAB untuk model *neural networks*.

## 📝 Referensi

Jika Anda menggunakan referensi dari studi ini, silakan kutip:

> Akbar, R., et al. (2025). *From Traditional to Neural: Comparative Forecasting of Indonesian Export Value Using SARIMA, Holt-Winters, LSTM, and NARNN*.

---
*Dikembangkan untuk tujuan penelitian akademik.*
