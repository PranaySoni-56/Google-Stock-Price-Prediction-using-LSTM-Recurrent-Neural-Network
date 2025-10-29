📈 Google Stock Price Prediction using LSTM Recurrent Neural Network
📝 Description

A deep learning model built with LSTM Recurrent Neural Networks to predict Google’s stock prices using historical data. The model learns temporal patterns from the past 60 days’ prices to forecast future stock trends with strong predictive accuracy.

🚀 Overview

This project applies Long Short-Term Memory (LSTM) networks to perform time series forecasting on stock price data.
By leveraging RNNs, it captures long-term dependencies and produces accurate, sequential predictions for stock market trends.

🧠 Project Summary:

This project builds an LSTM-based Recurrent Neural Network (RNN) to predict Google’s stock prices using historical data.
It trains on the last 60 days of stock prices to forecast the next day’s price — leveraging the power of sequential modeling with LSTM layers.

📘 Detailed Workflow

Dataset:
Uses Google_Stock_Price_Train.csv and Google_Stock_Price_Test.csv.
Target variable: “Open” stock price column.

Data Preprocessing:
Extracts the "Open" price.
Scales values using MinMaxScaler to range (0,1).
Creates a sliding window of 60 time steps to predict the next value.
Reshapes input to (samples, timesteps, features) for LSTM compatibility.

Model Architecture:
Sequential Keras model:
LSTM (50 units) + Dropout(0.2)
LSTM (50 units) + Dropout(0.2)
LSTM (50 units) + Dropout(0.2)
LSTM (50 units) + Dropout(0.2)
Dense (1 unit) — Output layer

Loss function: mean_squared_error

Optimizer: adam

Model Training:
Trained for 100 epochs, batch size = 32
Uses Google training stock prices

Testing and Prediction:
Combines training + test data to create inputs for testing.
Predicts stock prices for the test period.
Scales results back to original range using inverse_transform.

Visualization:
Plots Actual vs Predicted Google stock prices using Matplotlib.
Visualization clearly shows prediction trend accuracy.

Model Evaluation:
Evaluated using Root Mean Square Error (RMSE).

📊 Technologies Used:
Python
Keras / TensorFlow
NumPy, Pandas
Matplotlib
scikit-learn

📈 Results
RMSE ≈ 14.86
The model successfully captures stock price trends and produces predictions closely aligned with actual market data.
Visualization: Actual vs Predicted prices plotted over time.

📂 Project Structure
Google_Stock_Price_Prediction_using_LSTM_Recurrent_Neural_Network/
│
├── Google_Stock_Price_Prediction_using_LSTM_Recurrent_Neural_Network.ipynb
├── Google_Stock_Price_Train.csv
├── Google_Stock_Price_Test.csv
├── requirements.txt
└── README.md


👨‍💻 Author
Pranay Soni
Data Scientist | AI & ML Enthusiast
