# Predicting Stock Market Behaviour using Social Sentiments

A machine learning project that predicts short-term stock market movement (Up / Neutral / Down) from the sentiment of stock-related tweets combined with historical price data. Model development is done in a Jupyter notebook (`mani.ipynb`), and a multi-page **Streamlit** web app provides user registration, login and a predictor interface.

![Python](https://img.shields.io/badge/Python-3.9%2B-blue)
![Streamlit](https://img.shields.io/badge/Streamlit-Web%20App-red)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-orange)

---

## Overview

Stock prices are influenced by public opinion as well as financial data. This project:

1. Scores the sentiment of about 80,000 tweets about 25 popular stocks using VADER.
2. Aggregates sentiment per stock per day, separately for trading hours and non-trading hours.
3. Merges the sentiment features with daily stock price data from Yahoo Finance.
4. Labels each day as **Up (1)**, **Down (-1)** or **Neutral (0)** based on the closing price change.
5. Trains and compares Random Forest, Logistic Regression and SVM classifiers.

## Features

- Tweet sentiment analysis with NLTK VADER (compound, positive, neutral and negative scores)
- Intraday and outside-market-hours sentiment features (min, max, mean, percentiles)
- Market movement classification into three classes
- Comparison of three models using accuracy and confusion matrices
- Streamlit web app with Home, About, Register, Login and Predictor pages
- CSV upload for tweet data and stock data on the Predictor page, with data preview and statistics

## Dataset

| File | Description | Size |
|------|-------------|------|
| `stock_tweets.csv` | Tweets with columns `Date`, `Tweet`, `Stock Name`, `Company Name` | 80,793 tweets |
| `stock_yfinance_data.csv` | Daily OHLCV data with columns `Date`, `Open`, `High`, `Low`, `Close`, `Adj Close`, `Volume`, `Stock Name` | 6,300 rows |

- **Stocks covered (25):** TSLA, MSFT, PG, META, AMZN, GOOG, AMD, AAPL, NFLX, TSM, KO, F, COST, DIS, VZ, CRM, INTC, BA, BX, NOC, PYPL, ENPH, NIO, ZS, XPEV
- **Period:** September 2021 to September 2022
- After merging tweets and prices, the final dataset has 1,743 stock-days.

The dataset files are not included in this repository. Place them in the project folder and update the file paths in `mani.ipynb`.

## Methodology (notebook)

1. **Sentiment scoring:** VADER compound score for every tweet.
2. **Time split:** Tweets are grouped into a trading-hours window (5:30 AM to 12:30 PM) and an outside-hours window.
3. **Daily aggregation:** Mean, min, max and percentile sentiment per stock per day for both windows.
4. **Feature engineering:** Closing price change percentage, volume change percentage, high-low difference, open-close difference, and sentiment features.
5. **Labelling:** Based on `close_pct_change`:
   - above +5%: Up (1)
   - below -5%: Down (-1)
   - otherwise: Neutral (0)
6. **Training:** 80/20 train-test split (`random_state=42`), then Random Forest, Logistic Regression and SVM.

**Class distribution:** Neutral 1,382, Down 205, Up 156. The data is heavily imbalanced towards Neutral.

**Features used for training:** `close_pct_change`, `Min_sentiment_before_sod`, `Max_sentiment_before_sod`, `Min_sentiment_intraday`, `Max_sentiment_intraday`

## Results (notebook)

| Model | Test Accuracy |
|-------|---------------|
| Random Forest | 99.71% |
| Logistic Regression | 83.38% |
| SVM | 82.52% |

**Notes on these results:**
- The label is calculated from `close_pct_change`, which is also one of the input features. This explains the near-perfect Random Forest score, so it does not reflect real predictive power.
- About 79% of the samples are Neutral, so accuracy alone is misleading. Per-class precision, recall and F1 should also be checked.
- Removing `close_pct_change` from the features and using a time-based split would give a more realistic estimate.

## Web App

- **Register / Login:** Simple user accounts stored in a local CSV file.
- **Predictor page:** Upload the tweet CSV and the stock CSV to preview the data and see summary statistics. The prediction results section currently displays sample (placeholder) values and is not yet connected to the trained models from the notebook.

## Project Structure

```
Predicting-Stock-Market-behaviour-using-Social-Sentiments/
└── Project/
    ├── app.py              # Streamlit entry point and page routing
    ├── mani.ipynb          # Data processing, sentiment analysis and model training
    ├── users.csv           # User store for the demo app
    ├── pages/
    │   ├── home.py         # Landing page
    │   ├── about.py        # About page
    │   ├── login.py        # Login page
    │   ├── register.py     # Registration page
    │   └── predictor.py    # Upload data and view predictions
    └── utils/
        ├── auth.py         # Registration and login helpers
        ├── navbar.py       # Navigation bar
        └── styles.py       # Custom CSS styling
```

## Getting Started

### Prerequisites

- Python 3.9 or above
- pip

### Installation

```bash
git clone https://github.com/nkmani2002/Predicting-Stock-Market-behaviour-using-Social-Sentiments.git
cd Predicting-Stock-Market-behaviour-using-Social-Sentiments/Project

python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

pip install streamlit pandas numpy plotly scikit-learn nltk matplotlib seaborn openpyxl
```

Download the VADER lexicon once:

```python
import nltk
nltk.download('vader_lexicon')
```

### Run the web app

```bash
streamlit run app.py
```

The app opens at `http://localhost:8501`. Register a user, log in, then open the Predictor page to upload the tweet and stock CSV files.

### Run the notebook

Open `mani.ipynb` in Jupyter, update the CSV paths in the data loading cells, and run all cells.

## Tech Stack

| Area | Tools |
|------|-------|
| Language | Python |
| Web app | Streamlit |
| Sentiment analysis | NLTK VADER |
| ML models | scikit-learn (Random Forest, Logistic Regression, SVM) |
| Data handling | Pandas, NumPy |
| Visualisation | Plotly, Matplotlib, Seaborn |

## Future Improvements

- Remove the target-leaking feature and re-evaluate the models
- Use a time-based train-test split and handle class imbalance
- Connect the Predictor page to the trained models
- Store passwords securely (hashed) instead of in a plain CSV
- Try LSTM or transformer-based sentiment models such as FinBERT
- Add a `requirements.txt`
- Deploy online (Streamlit Community Cloud)

## Disclaimer

This project is for educational purposes only. It is not financial advice and should not be used for real investment decisions.

## Author

**nkmani2002**
GitHub: [@nkmani2002](https://github.com/nkmani2002)
