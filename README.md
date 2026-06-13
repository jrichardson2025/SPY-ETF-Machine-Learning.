# Hybrid Machine Learning Ensemble for SPY ETF Price Prediction

## 📌 Project Overview
This repository contains the code, data, and documentation for a predictive modeling pipeline designed to forecast the price movements of the SPDR S&P 500 ETF Trust (SPY). Developed as a capstone project (Data 690), this architecture leverages a hybrid machine learning approach to capture both short-term volatility and long-term market trends.

The primary objective is to engineer a robust trading signal mechanism by combining deep learning for sequential pattern recognition with traditional machine learning for feature importance and state detection.

## 🏗️ Technical Architecture
The core model is a hybrid ensemble utilizing three distinct algorithmic approaches:
* **Long Short-Term Memory (LSTM) Networks:** Utilized to capture sequential dependencies and time-series patterns within high-frequency price action.
* **Random Forests:** Deployed to evaluate feature importance, handle non-linear relationships, and mitigate the overfitting commonly associated with standalone neural networks.
* **Hidden Markov Models (HMM):** Integrated to detect latent market regimes (e.g., bull, bear, or highly volatile states), allowing the model to adapt its predictive weighting based on the current market environment.

## 🧰 Technology Stack
* **Language:** Python
* **Libraries & Frameworks:** Keras/TensorFlow (Deep Learning), Scikit-Learn (Ensemble Modeling & HMM), Pandas & NumPy (Data Engineering), Matplotlib & Seaborn (Data Visualization)
* **Environment:** Jupyter Notebook

## 📊 Data Engineering
The model is trained on a robust dataset comprising **50,000 rows** of historical intraday SPY price data. 
Feature engineering includes the integration of:
* Standard OHLCV (Open, High, Low, Close, Volume) data.
* Engineered technical indicators (Moving Averages, RSI, MACD).
* Integration of Federal Reserve macroeconomic indicators to provide broader market context and improve baseline accuracy.

## 🚀 How to Run
1. Clone this repository to your local machine.
2. Ensure you have the required dependencies installed (listed in the notebook).
3. Run `DATA690_Unit7Assgn_Code.ipynb` to view the data pipeline, model training process, and evaluation metrics. The accompanying dataset `SPY_Project_Sample (1).csv` is included for full reproducibility.
