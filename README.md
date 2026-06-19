# Restaurant Review Sentiment Analysis

## Overview

This project uses Natural Language Processing (NLP) to analyze restaurant reviews and classify them as positive or negative sentiments.

## Dataset

The dataset contains 1000 restaurant reviews with corresponding sentiment labels:

- 1 = Positive Review
- 0 = Negative Review

## Technologies Used

- Python
- Pandas
- NumPy
- NLTK
- Scikit-learn

## Project Workflow

### 1. Data Loading
Loaded restaurant reviews dataset using Pandas.

### 2. Text Preprocessing
- Removed special characters
- Converted text to lowercase
- Removed stopwords
- Applied stemming using PorterStemmer

### 3. Feature Engineering
Used Bag of Words (CountVectorizer) to convert text into numerical features.

### 4. Model Building
Trained a Machine Learning classification model on processed reviews.

### 5. Evaluation
Evaluated model performance using a Confusion Matrix.

## Results

Confusion Matrix:

```
[[107, 17],
 [47, 79]]
```

The model successfully predicts whether a restaurant review is positive or negative.

## Skills Demonstrated

- Natural Language Processing (NLP)
- Text Cleaning
- Feature Engineering
- Bag of Words
- Sentiment Analysis
- Machine Learning
- Scikit-learn

