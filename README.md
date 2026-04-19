# Movie Review Sentiment Analysis

##  Project Overview
This project focuses on building a machine learning model to classify movie reviews as **positive or negative** using Natural Language Processing (NLP) techniques.

The goal is to understand how text data can be converted into numerical features and used for sentiment classification.

---

## Dataset
- Source: Movie reviews dataset (Kaggle / IMDB-style dataset)
- Input feature: Movie review text
- Labels:
  - Positive review (1)
  - Negative review (0)

---

## Workflow

### 1. Data Preprocessing
- Removing HTML tags 
- Lowercasing text
- Removing punctuation & other special characters
- Stopword removal (if applied)
- Stemming

### 2. Feature Extraction
- Bag of Words using CountVectorizer
- Limited vocabulary using max_features

### 3. Model Used

- Multinomial Naive Bayes

---

## 🤖 Model Evaluation

### Train-Test Split Accuracy:
- ~0.846 (approx.)

### Cross Validation (5-Fold):
- Mean Accuracy: ~0.844

This shows the model is stable and generalizes well across different data splits.

---

## 📈 Key Learnings
- Text data can be converted into numerical form using vectorization techniques
- Multinomial Naive Bayes performs well for text classification tasks
- Cross-validation provides a more reliable estimate of model performance than a single train-test split
- Increasing dataset size improves model stability

---

## 🧪 Future Improvements
- Try TF-IDF instead of CountVectorizer
- Hyperparameter tuning using GridSearchCV
- Deploy as a web app using Streamlit

---

## 🛠️ Tech Stack
- Python
- Pandas
- Scikit-learn
- NLP (CountVectorizer)
- Machine Learning

---

