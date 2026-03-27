# Reliance-Market-Analysis

📊 Stock Analysis of Reliance Industries
📌 Overview

This project performs stock analysis on Reliance Industries Limited using historical market data. It applies technical indicators and visualization techniques to understand price trends, market momentum, and potential trading signals.

🎯 Objectives
Analyze stock price movements
Apply technical indicators (MA, RSI, MACD)
Visualize trends using interactive charts
Generate buy/sell/hold insights
Implement a basic machine learning model for prediction
📂 Dataset
Source: Yahoo Finance
Ticker Used: RELIANCE.NS
Data Type: Historical stock data (Open, High, Low, Close, Volume)
⚙️ Technologies Used
Python
Google Colab
Pandas
Plotly
Scikit-learn
📊 Features & Analysis
📈 Price Visualization
Line chart for price trends
Candlestick chart for detailed price movement
📉 Technical Indicators
Moving Averages (MA20, MA50): Identify trends
RSI: Detect overbought/oversold conditions
MACD: Analyze momentum and trend reversal
📊 Additional Analysis
Returns distribution (Histogram)
Rolling volatility (Risk analysis)
Correlation heatmap between indicators
Cumulative returns (Growth analysis)
🔔 Signal Detection
Buy signals when RSI < 30
Sell signals when RSI > 70
Visual markers on price chart
🤖 Machine Learning Model

A Random Forest Classifier is used to predict the next movement of the stock price.

Features Used:
Close price
Moving averages
RSI
MACD
Output:
Predicts whether the price will go UP or DOWN
🧠 Decision Logic

The final decision combines:

RSI indicator
Machine learning prediction

This hybrid approach improves interpretability and decision-making.

📸 Visualizations Included
Candlestick chart
Moving average chart
RSI plot
MACD plot
Heatmap
Buy/Sell signal chart
🚀 How to Run
Open Google Colab
Install required libraries:
pip install yfinance pandas plotly scikit-learn
Run the notebook step by step
View generated charts and analysis
📌 Conclusion

This project demonstrates how stock data can be analyzed using technical indicators and machine learning. It provides insights into market behavior and supports basic trading decisions.

🔮 Future Scope
Real-time stock monitoring system
Deep learning models (LSTM)
News sentiment analysis
Multi-stock portfolio analysis
