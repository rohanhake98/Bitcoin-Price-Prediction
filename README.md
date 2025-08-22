# Bitcoin Price Prediction using LSTM

This project implements a Long Short-Term Memory (LSTM) neural network to predict Bitcoin prices using historical data.

## Project Structure
- `bitcoin-price-prediction-using-lstm.ipynb`: Main Jupyter notebook containing the LSTM model implementation
- `BTC-USD.csv`: Historical Bitcoin price data from Yahoo Finance
- `requirements.txt`: Python package dependencies

## Setup Instructions

1. Create a virtual environment (recommended):
```bash
python -m venv venv
# On Windows:
venv\Scripts\activate

# On Unix/MacOS:
source venv/bin/activate
```

2. Install required packages:
```bash
pip install -r requirements.txt
```

3. Launch Jupyter Notebook:
```bash
jupyter notebook
```

4. Open `bitcoin-price-prediction-using-lstm.ipynb` and run the cells sequentially

## Project Components
1. Data Loading and Preprocessing
2. Exploratory Data Analysis (EDA)
3. LSTM Model Building
4. Price Prediction
5. Model Evaluation

## Dataset
The project uses historical Bitcoin price data (BTC-USD) from Yahoo Finance, including features like:
- Opening price
- Closing price
- High and Low prices
- Trading volume
- Adjusted closing price

## Model Architecture
The LSTM model is implemented using TensorFlow/Keras and includes:
- LSTM layers for sequence learning
- Dense layers for prediction
- Dropout layers for preventing overfitting