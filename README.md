# SPY ETF Predictive Engine: Macro-Augmented Hybrid Ensemble

## 📌 Project Overview
This repository contains a quantitative machine learning pipeline designed to forecast high-frequency intraday price movements of the SPDR S&P 500 ETF Trust (SPY). Moving beyond traditional standalone models, this project utilizes a hybrid ensemble architecture that fuses micro-level technical indicators with macro-level economic context.

## 🏗️ Technical Architecture
The predictive engine relies on three distinct quantitative models working in concert:
* **Long Short-Term Memory (LSTM):** Captures non-linear sequential dependencies and micro-trends within the high-frequency price action.
* **Hidden Markov Model (HMM):** Deploys a Gaussian HMM to classify latent volatility regimes (states) to provide market context.
* **Macro-Augmented Random Forest:** Acts as the final meta-learner, evaluating 17+ engineered technical features alongside Federal Reserve interest rate data to generate a final, high-confidence price forecast.

## 📊 Data Engineering: Cross-Frequency Fusion
A core technical challenge of this pipeline is cross-frequency data fusion. The architecture successfully ingests 1-minute intraday SPY bars and merges them with slow-moving, monthly macroeconomic data (`FEDFUNDS`). A strict forward-fill (FFILL) methodology is applied to broadcast the monthly interest rate across the minute-bars, ensuring zero look-ahead bias or temporal data leakage during training.

## 🧰 Technology Stack
* **Language:** Python
* **Environment:** Jupyter Notebook
* **Key Libraries:** TensorFlow/Keras (Deep Learning), hmmlearn (Regime Detection), Scikit-Learn (Ensemble Modeling, KPIs), Pandas/NumPy (Data Fusion).

## 🚀 Repository Contents
* `SPY_Hybrid_Ensemble_Model.ipynb`: The primary executable pipeline containing data ingestion, feature engineering, model training, and performance evaluation.
* `SPY_Project_Sample (1).csv`: A localized sample of high-frequency intraday SPY price action.
* `FEDFUNDS.csv`: Historical Federal Reserve interest rate data used for macro-regime context.

## ⚙️ How to Run
To replicate this environment locally, ensure both CSV data files and the Jupyter Notebook are located in the same root directory. The pipeline utilizes relative paths and will autonomously ingest, merge, and evaluate the architecture top-to-bottom.

⚖️ Copyright & Licensing
© 2026 Jeffery Richardson. All Rights Reserved.
The code, architectures, and predictive models contained within this repository are proprietary. This repository is strictly for portfolio demonstration and academic review by prospective employers. Unauthorized reproduction, distribution, or commercial deployment of this architecture without explicit written consent is strictly prohibited.
