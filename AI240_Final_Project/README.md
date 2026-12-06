# Exoplanet or False Alarm? Classifying Kepler Objects of Interest

- **Name:** Abel Christy Anand
- **Course:** AI 240 - Programming Machine Learning, Fall 2026 (Bellevue College)
- **Assignment:** Final Machine Learning Project

## What the project achieves

NASA's Kepler space telescope found thousands of signals that might be planets passing in front of their stars. Many of them are not planets. Eclipsing binary stars, nearby bright stars and instrument noise can produce the same kind of dip in brightness.

This project trains machine learning models to predict whether a Kepler signal is a **confirmed planet** or a **false positive**, using only physical measurements of the signal, the possible planet and its star. A model like this can help astronomers decide which signals deserve expensive follow-up observation first.

- **Type of problem:** supervised binary classification
- **Target variable:** `koi_disposition` (1 = CONFIRMED, 0 = FALSE POSITIVE)
- **Features:** 13 measurements, including orbital period, transit depth and duration, planet radius, equilibrium temperature, signal-to-noise ratio, and the star's temperature, gravity, radius and brightness

Columns produced by NASA's own vetting process (`koi_pdisposition`, `koi_score`, the `koi_fpflag_*` flags and `kepler_name`) are removed because they give the answer away. The notebook shows this check in Section 2.4.

## Dataset

- **Name:** Kepler Exoplanet Search Results (NASA Exoplanet Archive, cumulative Kepler Objects of Interest table)
- **Download link:** https://www.kaggle.com/datasets/nasa/kepler-exoplanet-search-results
- **File in this folder:** `cumulative.csv`
- **Size:** 9,564 rows and 50 columns. The 7,316 rows labeled CONFIRMED or FALSE POSITIVE are used for training and testing. The 2,248 CANDIDATE rows have no known answer, so they are set aside and scored by the final model at the end.

## Machine learning algorithms used

1. Logistic Regression
2. Gaussian Naive Bayes
3. Decision Tree (depth chosen with 5-fold cross-validation)
4. Neural Network (multi-layer perceptron with two hidden layers)

## Machine learning libraries used

- **scikit-learn** - train/test split, cross-validation, imputation, scaling, all four models and the evaluation metrics
- **pandas** and **NumPy** - loading, cleaning and transforming the data
- **Matplotlib** and **Seaborn** - data exploration and results charts

## Results

Scores on the held-out test set (20% of the labeled data, 1,464 signals):

| Model | Accuracy | Precision | Recall | F1 score | ROC AUC |
|---|---|---|---|---|---|
| Neural Network | 0.919 | 0.896 | 0.841 | 0.867 | 0.973 |
| Decision Tree | 0.891 | 0.807 | 0.858 | 0.832 | 0.941 |
| Logistic Regression | 0.850 | 0.787 | 0.715 | 0.749 | 0.921 |
| Naive Bayes | 0.769 | 0.589 | 0.876 | 0.704 | 0.873 |

A baseline that always predicts "false positive" gets 0.686 accuracy, so every model beats it. The neural network performs best overall. Exact numbers can change slightly with a different scikit-learn version.

## Files

| File | Description |
|---|---|
| `Exoplanet_or_False_Alarm_Final_Project.ipynb` | Jupyter Notebook with the full implementation: description, data exploration, preprocessing, modeling, evaluation and conclusions |
| `cumulative.csv` | The dataset |
| `README.md` | This file |

## How to run

1. Keep `cumulative.csv` in the same folder as the notebook.
2. Open the notebook in Jupyter and choose **Run All**.

Requires Python 3 with pandas, NumPy, Matplotlib, Seaborn and scikit-learn (all included with Anaconda).
