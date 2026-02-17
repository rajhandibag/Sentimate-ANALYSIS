# 🎬 Movie Sentiment Analysis using NLP & Machine Learning

## 📌 Project Overview

This project performs **Sentiment Analysis on Movie Reviews** using Natural Language Processing (NLP) and Machine Learning techniques.
It classifies movie reviews as **Positive** or **Negative** based on the textual content.

---

## 🧠 Problem Statement

Understanding user opinions from textual data is a key task in NLP.
The goal of this project is to automatically determine whether a movie review expresses a **positive** or **negative** sentiment.

---

## 🛠️ Techniques Used

### 🔹 Text Preprocessing

* Converted text to lowercase
* Removed punctuation
* Removed stopwords

---

### 🔹 Feature Extraction

* Applied **Bag of Words (BoW)** using CountVectorizer
* Converted text data into numerical vectors for machine learning models

---

### 🔹 Machine Learning Models Used

* Logistic Regression
* Linear Support Vector Machine (Linear SVM)

---

## 📊 Dataset

* IMDB Movie Reviews Dataset
* Contains 50,000 movie reviews labeled as:

  * Positive
  * Negative

Dataset Link:
https://www.kaggle.com/datasets/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews

---

## 🚀 Project Workflow

1. Load Dataset
2. Text Cleaning
3. Stopword Removal
4. Feature Extraction using Bag of Words
5. Train-Test Split
6. Model Training using:

   * Logistic Regression
   * Linear SVM
7. Model Evaluation
8. Sentiment Prediction on Custom Input

---

## 📈 Results

| Model               | Accuracy |
| ------------------- | -------- |
| Logistic Regression | **87%**  |
| Linear SVM          | **85%**  |

Logistic Regression achieved the highest accuracy in this project when trained on Bag of Words features.

---

## 🧪 Sample Prediction

Input:

> The movie was really interesting and engaging

Output:

> Positive Review ✅

---

## 📂 Project Files

* sentiment_analysis.ipynb
* dataset_link.txt
* README.md

---

## 📌 Conclusion

Logistic Regression and Linear SVM models were successfully used to classify movie reviews into positive and negative sentiments.
Among the two models, **Logistic Regression achieved the highest accuracy of 87%**, performing better than Linear SVM on Bag of Words features.

---

## 🔮 Future Improvements

* Use TF-IDF instead of BoW
* Apply N-grams
* Use Deep Learning (LSTM)
* Apply Transformer models like BERT
