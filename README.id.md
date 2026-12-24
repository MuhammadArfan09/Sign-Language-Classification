<div align="center">

[English](README.md) | **Bahasa Indonesia**

# 🤟 Sign Language Classification

### Klasifikasi alfabet Bahasa Isyarat Indonesia dengan LightGBM yang dibangun dari nol

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-from%20scratch-013243?logo=numpy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![Status](https://img.shields.io/badge/status-dalam%20pengembangan-yellow)

*Membantu menjembatani komunikasi antara teman tuli, teman wicara, dan teman dengar.*

</div>

---

## 📖 Tentang Proyek

Tidak semua orang memahami bahasa isyarat. Proyek ini mencoba mengenali huruf **A–Z BISINDO** dari koordinat titik-titik tangan (*hand landmarks*).

Algoritma *gradient boosting* bergaya LightGBM ditulis sendiri dengan **NumPy**, tanpa memakai library `lightgbm`, sehingga setiap langkahnya bisa dipelajari.

Proyek ini adalah hasil pengerjaan saya pada **LKS tingkat Kota Malang 2026**, bidang lomba Artificial Intelligence.

## 🏆 Tentang Lomba

Soal LKS ini bertema **Sistem Penerjemah Bahasa Isyarat BISINDO dengan MediaPipe dan LightGBM**, dengan empat tahap pengerjaan:

| Tahap | Materi | Waktu |
|---|---|---|
| I | Exploratory Data Analysis | 2 jam |
| II | Data Preprocessing | 2 jam |
| III | Implementasi LightGBM | 6 jam |
| IV | Evaluasi Model | 2 jam |

## 🔄 Alur Kerja

```mermaid
flowchart LR
    A[✋ Gestur tangan] --> B[📍 MediaPipe<br/>hand landmarks]
    B --> C[📄 Data CSV]
    C --> D[🧹 Preprocessing]
    D --> E[🌳 LightGBM<br/>from scratch]
    E --> F[🔤 Huruf A–Z]
```

> Notebook ini dimulai dari data CSV. Kode ekstraksi landmark dengan MediaPipe belum disertakan.

## 📊 Dataset

| Informasi | Nilai |
|---|---|
| Jumlah sampel | 49.107 |
| Jumlah kelas | 26 (A–Z) |
| Jumlah fitur | 126 (2 tangan × 21 titik × koordinat x, y, z) |
| Sampel per kelas | 1.491 – 2.495 |
| Data duplikat | 0 |
| Sel kosong | 1.996.344 |

💡 **Temuan menarik:** jumlah sel kosong setara dengan 63 fitur tangan kedua pada 31.688 sampel (sekitar 65% data). Ini mengindikasikan sebagian besar sampel hanya merekam satu tangan.

## 🧠 Isi Notebook

1. **Business Understanding**: latar belakang dan tujuan.
2. **EDA**: struktur data, *missing value*, duplikasi, korelasi, dan distribusi fitur.
3. **Preprocessing**: *stratified split* (80% train, 16% validasi, 4% test), pengisian nilai kosong, dan *label encoding*.
4. **Modeling**: komponen yang ditulis manual:
   - perhitungan *gradient* dan *hessian* (softmax multikelas)
   - *histogram binning* (maksimal 255 bin)
   - pencarian *split* terbaik
   - pertumbuhan pohon dan *boosting*
   - *hyperparameter tuning*
5. **Evaluation**: *confusion matrix*, precision, recall, F1-score, accuracy, MCC, dan uji ketahanan terhadap *noise*.
6. **GUI**: aplikasi Tkinter untuk mengimpor CSV dan memprediksi huruf.

## 🚀 Cara Menjalankan

```bash
git clone https://github.com/MuhammadArfan09/Sign-Language-Classification.git
cd Sign-Language-Classification
pip install pandas numpy seaborn matplotlib jupyter
jupyter notebook main.ipynb
```

Letakkan dataset dengan nama `Copy of bisindo_final.csv` di folder yang sama dengan `main.ipynb`. GUI membutuhkan **Tkinter** dan lingkungan desktop (tidak berjalan di Google Colab).

## 📁 Struktur Repository

```
.
├── main.ipynb                  # Analisis, model, evaluasi, dan GUI
├── Copy of bisindo_final.csv   # Dataset landmark tangan
├── README.md                   # English
└── README.id.md                # Bahasa Indonesia
```

## 🗺️ Roadmap

- [x] Exploratory Data Analysis
- [x] Preprocessing
- [ ] Menyempurnakan implementasi model
- [ ] Melaporkan hasil evaluasi
- [ ] Menyelesaikan GUI
- [ ] Prediksi *real-time* lewat webcam dengan MediaPipe

## 🤝 Kontribusi

Saran dan perbaikan sangat diterima. Silakan buka *issue* atau kirim *pull request*.

## 👨‍💻 Pembuat

Dibuat oleh [@MuhammadArfan09](https://github.com/MuhammadArfan09)

---

<div align="center">

⭐ Jika proyek ini bermanfaat, beri bintang ya!

</div>