# 📈 Agentic AI Stock Market Prediction Dashboard

## Overview

The **Agentic AI Stock Prediction Dashboard** is an intelligent, interactive Jupyter-based tool designed for analyzing and predicting NIFTY 50 stock movements. It combines cutting-edge machine learning (LSTM neural networks) with real-time sentiment analysis powered by Groq AI to deliver actionable investment insights.

### Key Features

- **LSTM-Based Price Prediction**: Uses a trained LSTM model with 60-day historical sequences of technical indicators (Close, Volume, RSI, MACD, SMA_50, ATR)
- **AI Sentiment Analysis**: Leverages Groq's LLaMA 3.3 model to analyze recent news headlines and assess market sentiment
- **Hybrid Signals**: Combines technical predictions with sentiment data to generate BUY/SELL/HOLD signals
- **Risk Assessment**: Evaluates risk levels (LOW/MEDIUM/HIGH) based on sentiment volatility and confidence scores
- **Price Targets**: Provides predicted price ranges with upper and lower bands
- **All NIFTY 50 Stocks**: Supports 50 major Indian stocks plus Nifty indices
- **Interactive Dashboard**: User-friendly Jupyter widget interface for real-time analysis

### How It Works

1. **Data Fetching**: Retrieves 1 year of historical stock data using yfinance
2. **Technical Indicators**: Calculates RSI, MACD, SMA-50, and ATR
3. **LSTM Prediction**: Processes 60-day sequences through a pre-trained LSTM model to predict next-day closing price
4. **News & Sentiment**: Fetches recent headlines and uses Groq AI to perform financial sentiment analysis
5. **Signal Fusion**: Combines LSTM predictions with sentiment scores to adjust price targets
6. **Risk Analysis**: Generates final recommendations with confidence levels and risk ratings

---

## Prerequisites

Before running this project, ensure you have:

- **Python 3.8+** installed
- **Jupyter Notebook or JupyterLab**
- **API Keys** (free or paid):
  - [Groq API Key](https://console.groq.com/keys) — for LLM sentiment analysis
  - [Finnhub API Key](https://finnhub.io/) — for financial news
  - [NewsAPI Key](https://newsapi.org/) — alternative news source

---

## Installation & Setup

### Step 1: Clone or Download the Project

```bash
git clone <repository-url>
cd Agentic-AI-Stock-Market-Prediction-Dashboard
```

### Step 2: Create a Virtual Environment (Recommended)

```bash
python -m venv venv
# On Windows
venv\Scripts\activate
# On macOS/Linux
source venv/bin/activate
```

### Step 3: Install Required Packages

```bash
pip install -r requirements.txt
```

**Key dependencies:**
- `tensorflow` — LSTM model framework
- `pandas`, `numpy` — Data manipulation
- `yfinance` — Historical stock data
- `ipywidgets` — Jupyter UI components
- `joblib` — Model scaler serialization
- `requests` — API calls

### Step 4: Configure API Keys

Open `dashboard.ipynb` and fill in the API keys in the **Config** cell (lines 17-22):

```python
GROQ_API_KEY  = "your_groq_api_key"
FINNHUB_API_KEY = "your_finnhub_api_key"
NEWSAPI_KEY   = "your_newsapi_key"
```

### Step 5: Verify Required Files

Ensure these files exist in the project directory:

- `technical_lstm_model.keras` — Pre-trained LSTM model
- `scaler.pkl` — MinMaxScaler for feature normalization
- `dashboard.ipynb` — Main dashboard notebook

---

## How to Run

### Option 1: Jupyter Notebook

```bash
jupyter notebook dashboard.ipynb
```

Then execute all cells or use Cell → Run All.

### Option 2: JupyterLab

```bash
jupyter lab dashboard.ipynb
```

### Step-by-Step Execution

1. **Run Setup Cells**: Execute the first few cells to import libraries and load configuration
2. **Select a Stock**: Use the dropdown menu to choose a NIFTY 50 stock (e.g., "Reliance Industries")
3. **Click "Run Prediction"**: Initiates the 6-step analysis process:
   - [1/6] Fetching market data
   - [2/6] Fetching news headlines
   - [3/6] Analyzing sentiment via Groq
   - [4/6] Running LSTM prediction
   - [5/6] Combining signals
   - [6/6] Generating analysis

4. **View Results**: Displays:
   - Current price and change percentage
   - LSTM-predicted price
   - Sentiment score and label (VERY_BULLISH to VERY_BEARISH)
   - Final price target with confidence bands
   - Signal (BUY/SELL/HOLD) and risk level
   - AI-generated plain English analysis

---

## Project Files

| File | Purpose |
|------|---------|
| `dashboard.ipynb` | Main interactive dashboard |
| `model_build.ipynb` | LSTM model training notebook (reference) |
| `technical_lstm_model.keras` | Trained LSTM model (60-day sequences) |
| `scaler.pkl` | MinMaxScaler for feature normalization |
| `grouped_stock_data_final.csv` | Historical training data |
| `final_dataset_technical.csv` | Dataset with computed indicators |
| `lstm_predictions.csv` | Sample predictions for validation |
| `README.md` | This file |

---

## Configuration Details

### Model Parameters

```python
SEQUENCE_LEN = 60           # Days of history for LSTM input
FEATURES = ['Close', 'Volume', 'RSI', 'MACD', 'SMA_50', 'ATR']
```

### Supported Stocks (NIFTY 50)

Examples: RELIANCE.NS, TCS.NS, HDFCBANK.NS, INFY.NS, ICICIBANK.NS, and 45 others.
Full list available in the `TICKER_TO_NAME` dictionary in the notebook.

---

## Important Notes

⚠️ **Disclaimer**: This dashboard is for **educational purposes only** and should not be considered financial advice. Always consult with a qualified financial advisor before making investment decisions.

- Predictions are based on historical patterns and current sentiment; market conditions can change rapidly
- API rate limits apply; monitor usage to avoid exceeding free tier limits
- Model performance varies by stock; high-volatility stocks may have lower accuracy
- News sentiment can be affected by market conditions outside India

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| API Key errors | Verify keys are correctly set in Config cell |
| Model not found | Ensure `technical_lstm_model.keras` and `scaler.pkl` exist |
| Insufficient data | Some stocks may have <60 days clean data; try another stock |
| Timeout errors | Check internet connection; APIs may be rate-limited |
| Widget display issues | Run `jupyter nbextension enable --py widgetsnbextension` |

---

## Future Enhancements

- Real-time predictions with automated alerts
- Portfolio analysis and multi-stock comparison
- Model retraining pipeline with fresh data
- Mobile app integration
- Advanced visualization with Plotly/Dash

---

## License

Open source | Educational use | See LICENSE file for details

---

**Created with ❤️ for Indian stock market enthusiasts and data science learners.**  
