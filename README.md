# Book Review Sentiment Analysis using Scikit-Learn

## Overview

This project demonstrates how to build a Machine Learning model for **sentiment analysis of book reviews** using **Python** and **Scikit-Learn**.

The model is trained on a dataset of book reviews and learns to classify reviews as:

* Positive
* Negative
* Neutral

The project covers the complete machine learning workflow, from loading data to training, evaluating, tuning, and saving models.

---

## Machine Learning Workflow

The project follows these steps:

1. Define the problem
2. Collect and load data
3. Process and prepare data
4. Build machine learning models
5. Evaluate model performance
6. Improve performance through hyperparameter tuning
7. Save and reload trained models

---

## Dataset

The dataset used is:

```text
Books_small.json
```

Each review contains:

* `reviewText` → Review text
* `overall` → Rating score

Example:

```json
{
  "reviewText": "Love the book, great story line!",
  "overall": 5.0
}
```

---

## Project Structure

```text
ml_scikit/
│
├── Books_small.json
├── scikittutorial.ipynb
├── sentiment_classifier.pkl
└── README.md
```

---

## Technologies Used

* Python
* Scikit-Learn
* NumPy
* JSON
* Pickle

---

## Sentiment Classification Logic

Ratings are converted into sentiment categories:

| Rating | Sentiment |
| ------ | --------- |
| 1 - 2  | NEGATIVE  |
| 3      | NEUTRAL   |
| 4 - 5  | POSITIVE  |

---

## Data Preparation

Custom classes are used:

### Sentiment Class

Stores sentiment labels:

```python
class Sentiment:
    NEGATIVE = "NEGATIVE"
    NEUTRAL = "NEUTRAL"
    POSITIVE = "POSITIVE"
```

### Review Class

Stores:

* Review text
* Rating score
* Sentiment label

### ReviewContainer Class

Provides:

* Text extraction
* Sentiment extraction
* Dataset balancing


Example results:

| Model               | Accuracy |
| ------------------- | -------- |
| SVM                 | 70%      |
| Decision Tree       | 70%      |
| Logistic Regression | 73.3%    |
| Tuned SVM           | 80%      |



## Learning Outcomes

Through this project, you will learn:

* Text preprocessing
* Sentiment analysis
* TF-IDF vectorization
* Train-test splitting
* Classification algorithms
* Model evaluation
* F1 score analysis
* Hyperparameter tuning
* Model persistence with Pickle



