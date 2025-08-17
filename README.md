# Fake-new-detection
A machine learning project that classifies news articles as Fake or Real using TF-IDF vectorization and models like Logistic Regression and SVM. Achieves 98–99% accuracy on benchmark datasets.
# 📰 Fake News Detection using NLP

## 📌 Project Overview
Fake news is a serious problem in today's digital world. This project aims to classify news articles as **FAKE** or **REAL** using Natural Language Processing (NLP) and Machine Learning techniques.

We used:
- Dataset from Kaggle (`Fake.csv` and `True.csv`)
- Text preprocessing (cleaning, stopword removal)
- TF-IDF vectorization for feature extraction
- ML models: Logistic Regression & Support Vector Machine (SVM)

✅ Achieved **~99% accuracy** with SVM

---

## ⚙️ Features
- Preprocesses raw news text (cleaning, lowercasing, stopword removal)
- Converts text into numerical features using **TF-IDF**
- Trains models (Logistic Regression, SVM) for classification
- Evaluates with accuracy, precision, recall, F1-score
- Visualizes confusion matrices
- Real-time prediction support (with Streamlit app)

---

## 📂 Dataset
The dataset consists of:
- **True.csv** → Real news articles  
- **Fake.csv** → Fake news articles  

Columns:
- `title`: Headline of the article
- `text`: Full article content
- `subject`: News category (politics, world, etc.)
- `date`: Published date
- `label`: (Added) 0 = Fake, 1 = Real

---

## 🛠️ Tech Stack
- **Python**
- **Pandas / NumPy**
- **Scikit-learn**
- **Matplotlib / Seaborn**
- **Streamlit (for real-time app)**

---

## 🚀 How to Run

### 1️⃣ Clone the repo
```bash
git clone https://github.com/your-username/fake-news-detection.git
cd fake-news-detection
