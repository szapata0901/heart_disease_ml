# Heart Disease Prediction with Machine Learning

Binary classification of heart disease using 1,000 patient records. The notebook covers data quality checks, EDA, model comparison, test evaluation and interpretation (permutation importance and SHAP).

It is a re-analysis of an existing public analysis, adapted with my own changes.

**[Open the notebook](heart_disease_ml.ipynb)** to see the code and outputs.

## Method
- Cholesterol values of 0 treated as missing and imputed with the training median
- Stratified 75/25 train/test split
- One-hot encoding and standard scaling
- 5-fold stratified cross-validation with grid search, selecting by ROC-AUC
- Models: Logistic Regression, KNN, Decision Tree, Random Forest, Gradient Boosting, SVM, Gaussian Naive Bayes, CatBoost and a dummy baseline

## Results (Gradient Boosting, test set, n = 250)
| Accuracy | Recall | Specificity | Precision | F1 | ROC-AUC |
|---|---|---|---|---|---|
| 0.992 | 0.993 | 0.990 | 0.993 | 0.993 | 1.000 |

## Limitations
- This performance is unusually high for clinical data.
- `slope` has 180 records with an undocumented value (0) and is strongly correlated with the target.
- Single data source, no external validation. **Not for clinical use.**
- The saved model does not include imputation or scaling: inputs must be preprocessed as in the notebook.

## How to reproduce
```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPO.git
cd YOUR_REPO
pip install -r requirements.txt jupyter
jupyter notebook heart_disease_ml.ipynb
```
Run all cells from the repository root.

**Google Colab:** upload the notebook, create a folder named `data` and upload the CSV into it, then run all cells.

## Data
Doppala, B. P. & Bhattacharyya, D. *Cardiovascular_Disease_Dataset*, Mendeley Data, V1.
DOI: [10.17632/dzz48mvjht.1](https://data.mendeley.com/datasets/dzz48mvjht/1). Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

The file is in `data/Cardiovascular_Disease_Dataset.csv`.
