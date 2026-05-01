# 📈 Stock Price Predictor using LSTM

A deep learning model that predicts Apple stock prices using LSTM neural networks built with TensorFlow and Keras.

## 🚀 Overview
This project uses 5 years of real Apple (AAPL) stock data fetched from Yahoo Finance to train an LSTM model that predicts future closing prices.

Results
- **Mean Absolute Error: $6.10** on unseen test data
- Model successfully captures stock price trends and patterns

 Tech Stack
- Python
- TensorFlow / Keras
- LSTM Neural Network
- NumPy & Pandas
- Matplotlib
- yfinance (Yahoo Finance API)

 Model Architecture
- LSTM Layer (50 units) → Dropout(0.2)
- LSTM Layer (50 units) → Dropout(0.2)
- Dense Layer (25 units)
- Dense Output Layer (1 unit)
- Total Parameters: 31,901

 Project Structure
- Data fetching & preprocessing
- Sequence creation (60-day windows)
- Model training (25 epochs)
- Prediction visualization

 How to Run
1. Open `stock_price_predictor.ipynb` in Google Colab
2. Run all cells sequentially
3. Change ticker symbol to predict any stock
