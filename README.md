# Summarization and Sentiment Analysis of Financial Texts

This project presents a complete NLP pipeline for analyzing financial textual data using extractive summarization and sentiment analysis techniques. The framework processes financial news, reports, and documents to generate concise summaries and detect market sentiment using both traditional NLP methods and transformer-based deep learning models such as FinBERT.

## Table of Contents
- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Workflow](#workflow)
- [Model Performance](#model-performance)
- [Results](#results)
- [Applications](#applications)
- [Authors](#authors)
- [References](#references)

## Overview

Financial news articles, reports, and online textual content contain valuable information that influences investment decisions and market perception. However, manually analyzing large volumes of financial text is time-consuming and inefficient.

This project develops a complete NLP framework that:
1. Extracts text from multiple sources
2. Cleans and preprocesses textual data
3. Generates concise summaries
4. Performs sentiment analysis on financial text
5. Applies machine learning and transformer models for sentiment classification

**Completed as part of the M.Sc. in Mathematics and Computing at IIT Guwahati.**

## Features

### Text Extraction
- Web scraping using requests and BeautifulSoup
- RSS feed extraction using feedparser
- PDF text extraction using PyPDF2
- TXT file processing

### Text Preprocessing
- Tokenization
- Stopword removal
- Lemmatization
- Frequency analysis
- TF-IDF vectorization
- Word embeddings

### Text Summarization
- **Luhn Summarizer** - Frequency-based, uses significant word clustering, computationally efficient
- **SumBasic Summarizer** - Probability-based extractive, reduces redundancy
- **TextRank Summarizer** - Graph-based ranking, produces more coherent summaries

### Sentiment Analysis
- Bag-of-Words approach
- VADER Sentiment Analysis
- TextBlob Sentiment Analysis
- SpaCy + TextBlob pipeline
- Machine Learning based classification
- FinBERT based financial sentiment analysis

## Tech Stack

### Programming Language
- Python 3.x

### Libraries and Frameworks
- **Data Processing**: NumPy, Pandas
- **NLP**: NLTK, SpaCy, TextBlob, Transformers
- **Machine Learning**: Scikit-learn
- **Sentiment Analysis**: VADER Sentiment
- **Data Extraction**: BeautifulSoup4, Requests, Feedparser, PyPDF2
- **Visualization**: Matplotlib, WordCloud

## Project Structure

```
├── Code/
│   ├── 01_Text_Extraction.ipynb
│   ├── 02_Text_Preprocessing.ipynb
│   ├── 03_Summarization_Sentiment_Analysis.ipynb
│   ├── 04_Comparing_Summarizers.ipynb
│   ├── 05_Sentiment_Analysis_Using_ML.ipynb
│   ├── 06_Sentiment_Analysis_Using_FinBERT.ipynb
│
├── Data/
│   ├── Dataset from Kaggle/
│   ├── AsianPaint-SR-2019.pdf
│   ├── AsianPaint-SR-2019.txt
│   ├── stocks.txt
│
├── LaTeX/
│
├── README.md
└── report.pdf
```

## Workflow

### 1. Data Collection
Financial text is collected from:
- Websites
- RSS feeds
- PDF documents
- TXT files

### 2. Text Preprocessing
- Lowercasing
- Tokenization
- Stopword removal
- Lemmatization
- Punctuation removal
- Feature extraction

### 3. Feature Engineering
- Document-Term Matrix (DTM)
- TF-IDF
- Word Embeddings

### 4. Text Summarization

- Luhn Algorithm
- SumBasic
- TextRank

### 5. Sentiment Analysis
- Lexicon-based methods (VADER, TextBlob)
- ML-based classification (Naive Bayes, Logistic Regression)
- Transformer-based financial NLP (FinBERT)


## Model Performance

| Model | Accuracy | Notes |
|-------|----------|-------|
| Logistic Regression | ~67% | Baseline model |
| FinBERT | ~72% | With improvements |

### Improvements Applied
- Feature reduction
- Bigram inclusion
- Data augmentation using back translation

## Results

- TextRank generated the most coherent summaries.
- Logistic Regression outperformed Naive Bayes on TF-IDF features.
- Data augmentation improved classification performance.
- FinBERT demonstrated strong understanding of financial terminology.


## Applications

- Financial news analysis
- Market sentiment detection
- Automated report summarization
- Investment research assistance
- Financial document intelligence




## Authors

**Debabrata Paul**  
**Prashant Kumar Chauhan**

Department of Mathematics  
Indian Institute of Technology Guwahati

### Supervisor
**Prof. Siddhartha Pratim Chakrabarty**  
Department of Mathematics, IIT Guwahati

## References

- [NLTK Documentation](https://www.nltk.org/)
- [SpaCy Documentation](https://spacy.io/)
- [Scikit-learn Documentation](https://scikit-learn.org/)
- [Hugging Face Transformers](https://huggingface.co/transformers/)
- [VADER Sentiment Analysis](https://github.com/cjhutto/vaderSentiment)
- [TextBlob Documentation](https://textblob.readthedocs.io/)