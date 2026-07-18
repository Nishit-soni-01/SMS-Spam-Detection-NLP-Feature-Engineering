# 📩 SMS Spam Detection & NLP Feature Engineering

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![scikit-learn](https://img.shields.io/badge/scikit--learn-Latest-orange.svg)
![NLTK](https://img.shields.io/badge/NLTK-NLP-green.svg)
![Gensim](https://img.shields.io/badge/Gensim-Word2Vec-yellow.svg)

## 📌 Project Overview
This project focuses on Natural Language Processing (NLP) techniques to classify SMS messages as either "Spam" or "Ham" (Not Spam). It demonstrates a clear progression from foundational text preprocessing and vectorization techniques to advanced word embeddings.

## ⚙️ Techniques Explored
1. **Data Cleaning & Preprocessing:** 
   - Regular Expressions (Regex) for text normalization.
   - Stopword removal to filter out non-informative words.
   - Stemming (`PorterStemmer`) and Lemmatization (`WordNetLemmatizer`) for morphological analysis.
2. **Feature Engineering:**
   - **Bag of Words (BoW):** Extracting features using `CountVectorizer` (up to 2500 max features, utilizing unigrams and bigrams).
   - **Word Embeddings:** Implementing Word2Vec using the `gensim` library, including loading pre-trained weights (`word2vec-google-news-300`) and training a custom Word2Vec model from scratch.
3. **Machine Learning Classification:**
   - Training a `MultinomialNB` (Naive Bayes) classifier on the BoW features.

## 📊 Performance Comparison
<img width="1108" height="655" alt="Screenshot 2026-07-18 171140" src="https://github.com/user-attachments/assets/f6f0efb0-bae3-45fd-8acd-06176b306e33" />


## 🚀 Results
The Multinomial Naive Bayes model trained on the Bag-of-Word representation achieved an outstanding **Accuracy of 98.57%** on the test dataset.

## 🛠️ Installation & Setup
1. Clone this repository:
   ```bash
   git clone [https://github.com/yourusername/sms-spam-nlp.git](https://github.com/yourusername/sms-spam-nlp.git)
