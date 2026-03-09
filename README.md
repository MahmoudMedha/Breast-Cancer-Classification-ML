# Breast Cancer Classification (Encoder–Decoder Pipeline)

This project demonstrates how to build and evaluate a breast cancer diagnosis pipeline using Logistic Regression with an encoder–decoder style preprocessing step.

## 📌 Overview

- **Goal**: Build a model to classify breast tumors as malignant or benign using Logistic Regression.
- **Inputs**: 30 numerical features extracted from fine needle aspiration (FNA) images.
- **Output**: Binary classification:
  - `M` = Malignant
  - `B` = Benign

## 🗂️ Key Files

- `breast_cancer_classification.ipynb` - Jupyter notebook containing data exploration, preprocessing, model training, and evaluation.
- `data.csv` - The dataset used (Breast Cancer Wisconsin Dataset).

## ▶️ How to Run

1. **Open the notebook**:
   - Open `breast_cancer_classification.ipynb` in Visual Studio Code or Jupyter Notebook.

2. **Ensure the data is available**:
   - Make sure `data.csv` is in the same folder as the notebook.

3. **Run the cells**:
   - Execute the notebook from top to bottom (Run All) step by step.

## ✅ What’s Included

- **EDA (Exploratory Data Analysis)**: class distribution, feature distributions, correlation analysis.
- **Data cleaning**: drop `Unnamed: 32` and `id`, encode target values (`M` → 1, `B` → 0).
- **Feature scaling**: use `RobustScaler` to standardize features.
- **Classification models**:
  - Logistic Regression (no regularization)
  - Logistic Regression with L1 (Lasso)
  - Logistic Regression with L2 (Ridge)
  - Logistic Regression with Elastic Net
  - Logistic Regression implemented from scratch using Gradient Descent
- **Evaluation metrics**: Accuracy, Precision, Recall, F1-score.

## 🎬 Screencast / Screenshot Guidance

To document the project with a screencast or screenshots:

1. **Windows options**:
   - Use **Xbox Game Bar**: press `Win + G` and start screen recording.
   - Or use **OBS Studio** (free) to record the screen and export a video.

2. **Screenshots**:
   - Press `Win + Shift + S` to capture a portion of the screen.
   - Use the **Snipping Tool** to save images directly.

3. **What to capture**:
   - Running key cells in the notebook.
   - Displayed charts (distributions, correlation matrix, confusion matrix).
   - Comparison of model results.

## 🧩 Tips

- If you get an error reading `data.csv`, confirm that the file exists in the same folder and the filename matches exactly.
- You can change the `test_size` parameter in the train/test split cell to evaluate model behavior with different test proportions.

---
**Good luck!** If you want a deeper explanation for any part (cell-by-cell walkthrough, model improvements, or saving/loading the trained model), just ask and I’ll help.
