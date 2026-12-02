# Fake News Detection 📰

A Natural Language Processing (NLP) project focused on preparing and analyzing news text for fake news detection using Python.

## 🎯 Project Overview

This project explores text preprocessing techniques to prepare news articles for a machine learning-based fake news classification task.

## 🛠️ Technologies

- Python
- Pandas & NumPy
- NLTK
- Scikit-learn
- TF-IDF
- Regular Expressions (Regex)

## ⚙️ Project Workflow

### 1. Data Exploration
- Load and explore the news dataset.
- Analyze labels and missing values.
- Prepare the dataset for text processing.

### 2. Language Detection
- Identify the language of news articles.
- Filter English-language content.

### 3. Text Preprocessing
- Remove HTML tags.
- Remove URLs and email addresses.
- Remove emojis and unwanted characters.
- Normalize spaces.
- Convert text to lowercase.
- Remove punctuation and numbers.
- Remove English stopwords.
- Apply lemmatization using NLTK.

## 📂 Project Structure

```text
fake-news-detection/
│
├── fake_news_detection.ipynb
├── README.md
└── requirements.txt
```

## 🚀 Getting Started

Clone the repository:

```bash
git clone https://github.com/shaymabd/fake-news-detection.git
```

Install dependencies:

```bash
pip install numpy pandas nltk scikit-learn langdetect
```

Download the required NLTK resources:

```python
import nltk

nltk.download('stopwords')
nltk.download('wordnet')
```

Open the notebook using Jupyter Notebook or Google Colab.

**Note:** The original notebook expects a `train.csv` dataset. Place the dataset in the appropriate location before running the notebook.

## 👩‍💻 Author

**Chayma Bdiri**

Engineering Student in Statistics and Information Analysis

Interested in Data Science, Machine Learning and AI Engineering.

[GitHub](https://github.com/shaymabd)
