<div align="center">

**English** | [Bahasa Indonesia](README.id.md)

# 🤟 Sign Language Classification

### Indonesian Sign Language alphabet classification with LightGBM built from scratch

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-from%20scratch-013243?logo=numpy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![Status](https://img.shields.io/badge/status-in%20progress-yellow)

*Helping bridge communication between Deaf, speech-impaired, and hearing people.*

</div>

---

## 📖 About

Not everyone understands sign language. This project aims to recognize the **A–Z letters of BISINDO** (Indonesian Sign Language) from hand landmark coordinates.

A LightGBM-style gradient boosting algorithm is written by hand in **NumPy**, without the `lightgbm` library, so every step can be studied.

This is my work from the **2026 Malang City LKS** (vocational student skills competition), Artificial Intelligence category.

## 🏆 The Competition

The task was a **BISINDO sign language translation system using MediaPipe and LightGBM**, completed in four stages:

| Stage | Topic | Duration |
|---|---|---|
| I | Exploratory Data Analysis | 2 hours |
| II | Data Preprocessing | 2 hours |
| III | LightGBM Implementation | 6 hours |
| IV | Model Evaluation | 2 hours |

## 🔄 Pipeline

```mermaid
flowchart LR
    A[✋ Hand gesture] --> B[📍 MediaPipe<br/>hand landmarks]
    B --> C[📄 CSV data]
    C --> D[🧹 Preprocessing]
    D --> E[🌳 LightGBM<br/>from scratch]
    E --> F[🔤 Letter A–Z]
```

> The notebook starts from CSV data. The MediaPipe landmark extraction code is not included yet.

## 📊 Dataset

| Property | Value |
|---|---|
| Samples | 49,107 |
| Classes | 26 (A–Z) |
| Features | 126 (2 hands × 21 landmarks × x, y, z) |
| Samples per class | 1,491 – 2,495 |
| Duplicate rows | 0 |
| Empty cells | 1,996,344 |

💡 **Insight:** the number of empty cells equals the 63 second-hand features across 31,688 samples (about 65% of the data). This suggests most samples capture only one hand.

## 🧠 Notebook Contents

1. **Business Understanding**: background and goals.
2. **EDA**: data structure, missing values, duplicates, correlation, and feature distributions.
3. **Preprocessing**: *stratified split* (80% train, 16% validation, 4% test), missing value filling, and label encoding.
4. **Modeling**: hand-written components:
   - gradient and hessian computation (multiclass softmax)
   - *histogram binning* (up to 255 bins)
   - best split search
   - tree growth and boosting
   - *hyperparameter tuning*
5. **Evaluation**: *confusion matrix*, precision, recall, F1-score, accuracy, MCC, and a noise robustness test.
6. **GUI**: a Tkinter app to import a CSV and predict letters.

## 🚀 Getting Started

```bash
git clone https://github.com/MuhammadArfan09/Sign-Language-Classification.git
cd Sign-Language-Classification
pip install pandas numpy seaborn matplotlib jupyter
jupyter notebook main.ipynb
```

Place the dataset, named `Copy of bisindo_final.csv`, in the same folder as `main.ipynb`. The GUI requires **Tkinter** and a desktop environment (it does not run on Google Colab).

## 📁 Repository Structure

```
.
├── main.ipynb                  # Analysis, model, evaluation, and GUI
├── Copy of bisindo_final.csv   # Hand landmark dataset
├── README.md                   # English
└── README.id.md                # Bahasa Indonesia
```

## 🗺️ Roadmap

- [x] Exploratory Data Analysis
- [x] Preprocessing
- [ ] Refine the model implementation
- [ ] Report evaluation results
- [ ] Finish the GUI
- [ ] Real-time webcam prediction with MediaPipe

## 🤝 Contributing

Suggestions and improvements are welcome. Feel free to open an issue or submit a pull request.

## 👨‍💻 Author

Created by [@MuhammadArfan09](https://github.com/MuhammadArfan09)

---

<div align="center">

⭐ If you find this project useful, please give it a star!

</div>