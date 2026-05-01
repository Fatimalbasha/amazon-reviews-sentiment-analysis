# Sentiment Analysis of Amazon Mobile Reviews Using TextBlob

A Python-based sentiment analysis project that automatically classifies Amazon customer reviews as **Positive**, **Neutral**, or **Negative** using TextBlob's NLP capabilities.

---

## Project Overview

E-commerce platforms like Amazon receive thousands of product reviews daily. Manually analyzing this feedback is time-consuming and impractical at scale. This project builds a basic AI-powered sentiment analyzer that:

- Automatically classifies customer reviews by sentiment
- Visualizes sentiment distribution and patterns
- Provides actionable insights to sellers and manufacturers
- Evaluates potential misclassifications in the model

---

## Repository Contents

```
├── ARTI_303_Sentiment_Analysis.ipynb   # Main Jupyter Notebook
└── README.md
```

---

## Dataset

The dataset used is **Amazon Unlocked Mobile Reviews**, which contains customer reviews for various unlocked mobile phones sold on Amazon.

For this project, reviews were filtered to focus on the **Apple iPhone 4S 8GB (Unlocked)** — a product with **1,451 reviews**, providing a reliable sample size for analysis.

**Dataset columns include:**
- `Product Name`
- `Brand Name`
- `Price`
- `Rating` (1–5 stars)
- `Reviews` (text)

You can find the dataset on this link: [https://www.kaggle.com/datasets/PromptCloudHQ/amazon-reviews-unlocked-mobile-phones)](https://www.kaggle.com/datasets/PromptCloudHQ/amazon-reviews-unlocked-mobile-phones)

---

## Technologies Used

| Library | Purpose |
|---|---|
| `Python 3` | Core programming language |
| `Pandas` | Data loading, filtering, and manipulation |
| `TextBlob` | NLP-based sentiment analysis |
| `Matplotlib` | Data visualization |

---

## How It Works

### Sentiment Classifier

A custom function `sentimentAnalyzer(text)` uses TextBlob's polarity score to classify text:

```python
def sentimentAnalyzer(text):
    blob = TextBlob(str(text))
    polarity = blob.sentiment.polarity

    if polarity < -0.2:
        return 'Negative'
    elif polarity > 0.2:
        return 'Positive'
    else:
        return 'Neutral'
```

| Polarity Score | Sentiment |
|---|---|
| < -0.2 | Negative |
| -0.2 to 0.2 | Neutral |
| > 0.2 | Positive |

### Pipeline

1. **Load** the Amazon reviews dataset with Pandas
2. **Filter** for a product with 1,000+ reviews
3. **Apply** the `sentimentAnalyzer` to every review
4. **Enrich** the DataFrame with sentiment labels and polarity scores
5. **Visualize** results with bar charts, pie charts, and polarity histograms
6. **Analyze** misclassifications and generate recommendations

---

## Visualizations

The notebook generates 4 charts:
- **Bar chart** – count of Positive / Neutral / Negative reviews
- **Pie chart** – sentiment distribution as percentages
- **Grouped bar chart** – sentiment breakdown by star rating
- **Histogram** – distribution of polarity scores across all reviews

