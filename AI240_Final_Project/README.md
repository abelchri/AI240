# Exoplanet or False Alarm? Classifying Kepler Objects of Interest

**Name:** Abel Christy Anand

## What the project achieves

NASA's Kepler telescope found thousands of signals that might be planets passing in front of their stars, but many are false alarms caused by eclipsing stars or noise. This project trains machine learning models to predict whether a Kepler signal is a **confirmed planet** or a **false positive**, using 13 physical measurements of the signal, the object and its star. The best model is correct on about 92% of test signals.

## Dataset

Kepler Exoplanet Search Results (NASA Exoplanet Archive), file `cumulative.csv`.
Download link: https://www.kaggle.com/datasets/nasa/kepler-exoplanet-search-results

## Machine learning algorithms used

- Logistic Regression
- Gaussian Naive Bayes
- Decision Tree
- Neural Network (multi-layer perceptron)

## Machine learning libraries used

- scikit-learn
- pandas and NumPy
- Matplotlib and Seaborn
