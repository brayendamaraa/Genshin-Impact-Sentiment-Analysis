# Genshin-Impact-Sentiment-Analysis

📌 Overview

This project compares VADER and RoBERTa for sentiment analysis on player reviews of Genshin Impact. The goal is to evaluate how a lexicon-based approach and a transformer-based deep learning model perform on real-world gaming text.

🎯 Objectives

1. Analyze sentiment polarity (positive, negative, neutral) in Genshin Impact reviews

2. Compare performance between VADER and RoBERTa

3. Identify strengths and limitations of each model in handling informal language and domain-specific terms

🛠️ Methods

Data Source: https://www.kaggle.com/datasets/supriyoain/genshin-impact-google-play-reviews

Models:

1. VADER: Rule-based sentiment analyzer optimized for social media text

2. RoBERTa: Transformer-based model fine-tuned for sentiment classification

Evaluation Metrics: Accuracy, Precision, Recall, F1-score, Confusion Matrix

📊 Analysis

The project evaluates both quantitative performance metrics and qualitative prediction differences. Special attention is given to sarcasm, contextual sentiment, and gaming-specific vocabulary.

📈 Key Insights

1. VADER offers fast and interpretable results but struggles with nuanced context

2. RoBERTa demonstrates stronger contextual understanding and higher classification accuracy

3. The comparison highlights trade-offs between efficiency and predictive power

🚀 Technologies Used

1. Python

2. NLTK / VADER

3. Hugging Face Transformers (RoBERTa)

4. Pandas, NumPy, Scikit-learn
