# amazon-sentiment-analysis
Predicting customer sentiment and identifying product failure drivers in tech reviews using Logistic Regression and NLP
# Amazon Tech Review Sentiment Analysis

## 📌 Project Overview
This project uses **Natural Language Processing (NLP)** to analyze ~5,000 Amazon reviews for electronics. The goal was to build a model that can identify dissatisfied customers despite a massive data imbalance (93% positive reviews).

## 📊 Key Results
- **Model:** Logistic Regression with Balanced Class Weights.
- **Performance:** Achieved **81.5% Recall** for negative reviews.
- **Business Insight:** Product failure after several months is the #1 driver of negative sentiment, not technical performance.

## 🛠️ Tools Used
- **Python** (Pandas, NumPy)
- **Scikit-Learn** (TF-IDF Vectorization, Logistic Regression)
- **Matplotlib & Seaborn** (Data Visualization)

## 🚀 How to Run
1. Clone this repo.
2. Install requirements: `pip install -r requirements.txt`.
3. Run the Jupyter Notebook `amazon_sentiment_analysis.ipynb`.
