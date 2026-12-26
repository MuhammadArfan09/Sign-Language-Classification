<div align="center">

<img src="assets/banner.svg" alt="Sign Language Classification" width="900">

**English** | [Bahasa Indonesia](README.id.md)

**Reading BISINDO letters from hand points, with LightGBM written by hand.**

</div>

> [!NOTE]
> Work in progress. The model still needs refining, the GUI is unfinished, and no evaluation results are reported yet.

This project classifies the A–Z letters of BISINDO (Indonesian Sign Language). The boosting algorithm is written in NumPy without the `lightgbm` library, so every step can be read and studied. It comes from my work in the 2026 Malang City LKS (vocational student skills competition), Artificial Intelligence category.

## From hand to letter

Each hand is described by 21 points, and each point has x, y and z coordinates. With two hands, one sample has:

```text
2 × 21 × 3 = 126 numbers  →  one letter, A–Z
```

The notebook starts from CSV data. The MediaPipe code that extracts the points is not included yet.

## A clue in the empty cells

The dataset has 49,107 samples in 26 classes, between 1,491 and 2,495 per letter, with no duplicate rows. It also has 1,996,344 empty cells:

```text
1,996,344 ÷ 63 = 31,688 samples
```

63 is the number of features for one hand. The count matches about 65% of samples missing the second hand, which suggests most of them capture only one.

## What is built by hand

- Gradients and hessians for multiclass softmax
- Histogram binning, up to 255 bins
- Best split search
- Tree growth, boosting and hyperparameter tuning

The notebook also covers exploratory analysis, preprocessing (stratified split: 80% train, 16% validation, 4% test), evaluation code (confusion matrix, precision, recall, F1, accuracy, MCC, noise test) and a Tkinter GUI that reads a CSV.

## Run it

```sh
git clone https://github.com/MuhammadArfan09/Sign-Language-Classification.git
cd Sign-Language-Classification
pip install pandas numpy seaborn matplotlib jupyter
jupyter notebook main.ipynb
```

The dataset `Copy of bisindo_final.csv` must be in the same folder as `main.ipynb`. The GUI needs Tkinter and a desktop, so it does not run on Google Colab.

## Next

- [ ] Refine the model
- [ ] Report evaluation results
- [ ] Finish the GUI
- [ ] Real-time webcam prediction with MediaPipe

Suggestions are welcome through issues or pull requests.
