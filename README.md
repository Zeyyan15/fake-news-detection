# 📰 Fake News Prediction using Machine Learning

This project predicts whether a news article is **Real** or **Fake** using **Logistic Regression** and **NLP techniques**.  
The dataset is sourced from Kaggle’s **Fake and Real News Dataset**, and the model is trained on combined real and fake news articles.

---

## 📌 Features

- 🧹 **Data Preprocessing**
  - Handle missing values
  - Merge `title` and `text` columns
  - Apply **Stemming** and **Stopword removal**

- 🔠 **Feature Extraction**
  - TF-IDF Vectorization of textual data

- 🤖 **Model Training**
  - Logistic Regression Classifier

- 📈 **Evaluation**
  - Training and Testing Accuracy

- 🔮 **Prediction System**
  - Predict from dataset index
  - Predict from custom raw text

---

---

## 📊 Dataset

- **True.csv** → Real news articles  
- **Fake.csv** → Fake news articles  

Each dataset contains:
- `title`: Title of the article  
- `text`: Content of the article  
- `label`: 0 = Real, 1 = Fake (added during preprocessing)

Total samples after merging: **~44,000 articles**

Dataset source: [Fake and Real News Dataset (Kaggle)](https://www.kaggle.com/clmentbisaillon/fake-and-real-news-dataset)

---

---

## 🛠️ Tech Stack
Python 🐍

Pandas, NumPy → Data handling

NLTK → Text preprocessing (stopwords, stemming)

Scikit-learn → Model training & evaluation

Logistic Regression → Baseline classifier

---
