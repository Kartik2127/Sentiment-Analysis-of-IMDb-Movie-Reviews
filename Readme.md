# Sentiment Analysis of IMDb Movie Reviews

## Overview

This project is an end-to-end implementation of a machine learning model for sentiment analysis. The model is trained on the IMDb dataset of 50,000 movie reviews to classify them as either **positive** or **negative**.

The project demonstrates the complete NLP pipeline:
* Data Cleaning and Preprocessing
* Exploratory Data Analysis (EDA)
* Feature Extraction using TF-IDF
* Model Training and Evaluation
* Hyperparameter Tuning and Selection of the Best Model



## Tech Stack

* **Language:** Python
* **Libraries:** Scikit-learn, Pandas, NLTK, Matplotlib, Seaborn

## 📈 Methodology

1.  **Data Preprocessing:** The raw text data was cleaned by removing HTML tags, punctuation, and stopwords. Words were then reduced to their root form using stemming.
2.  **Feature Extraction:** The cleaned text was converted into numerical vectors using the TF-IDF (Term Frequency-Inverse Document Frequency) technique. The top 5000 features were selected.
3.  **Model Training:** Several classification models were trained and evaluated, including:
    * Logistic Regression
    * Random Forest Classifier
    * Decision Tree Classifier
    * ... (add the other models you used)
4.  **Model Selection:** The models were compared based on their accuracy on the test set.

## 📊 Results

The models were evaluated, and the best-performing model was selected for the final predictions.

* **Best Model:** `Logistic Regression` (or whichever won)
* **Accuracy:** `88.83%` (enter your best accuracy here)

