<div align="center">

<img src="assets/banner.svg" alt="Sign Language Classification" width="900">

[English](README.md) | **Bahasa Indonesia**

**Membaca huruf BISINDO dari titik tangan, dengan LightGBM yang ditulis sendiri.**

</div>

> [!NOTE]
> Masih dikerjakan. Model masih perlu disempurnakan, GUI belum selesai, dan hasil evaluasi belum dilaporkan.

Proyek ini mengklasifikasikan huruf A–Z BISINDO (Bahasa Isyarat Indonesia). Algoritma boosting-nya ditulis dengan NumPy tanpa library `lightgbm`, sehingga setiap langkahnya bisa dibaca dan dipelajari. Asalnya dari pengerjaan saya di LKS tingkat Kota Malang 2026, bidang Artificial Intelligence.

## Dari tangan ke huruf

Setiap tangan digambarkan dengan 21 titik, dan tiap titik punya koordinat x, y, z. Dengan dua tangan, satu sampel berisi:

```text
2 × 21 × 3 = 126 angka  →  satu huruf, A–Z
```

Notebook dimulai dari data CSV. Kode MediaPipe untuk mengambil titik-titiknya belum disertakan.

## Petunjuk dari sel kosong

Dataset berisi 49.107 sampel dalam 26 kelas, 1.491 sampai 2.495 per huruf, tanpa baris duplikat. Ada juga 1.996.344 sel kosong:

```text
1.996.344 ÷ 63 = 31.688 sampel
```

63 adalah jumlah fitur satu tangan. Angkanya setara dengan sekitar 65% sampel yang tidak punya data tangan kedua, jadi kemungkinan besar sebagian besar hanya merekam satu tangan.

## Yang ditulis sendiri

- Gradient dan hessian untuk softmax multikelas
- Histogram binning, maksimal 255 bin
- Pencarian split terbaik
- Pertumbuhan pohon, boosting, dan hyperparameter tuning

Notebook juga memuat analisis data, preprocessing (stratified split: 80% train, 16% validasi, 4% test), kode evaluasi (confusion matrix, precision, recall, F1, accuracy, MCC, uji noise), dan GUI Tkinter yang membaca CSV.

## Cara menjalankan

```sh
git clone https://github.com/MuhammadArfan09/Sign-Language-Classification.git
cd Sign-Language-Classification
pip install pandas numpy seaborn matplotlib jupyter
jupyter notebook main.ipynb
```

Dataset `Copy of bisindo_final.csv` harus satu folder dengan `main.ipynb`. GUI butuh Tkinter dan desktop, jadi tidak berjalan di Google Colab.

## Selanjutnya

- [ ] Menyempurnakan model
- [ ] Melaporkan hasil evaluasi
- [ ] Menyelesaikan GUI
- [ ] Prediksi real-time lewat webcam dengan MediaPipe

Saran bisa dikirim lewat issue atau pull request.
