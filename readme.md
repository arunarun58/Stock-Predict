````markdown
# Stock Price Prediction (Apple Example)

This project demonstrates a **simple machine learning model** that predicts the next day’s stock price using historical data from [Yahoo Finance](https://finance.yahoo.com/).  
It is built in **Python (Google Colab)** with `yfinance`, `scikit-learn`, and `matplotlib`.

## Features

- Downloads stock data using `yfinance`
- Trains a simple **Linear Regression** model
- Predicts the **next day’s closing price**
- Visualizes actual vs. predicted prices
- Works with **any stock ticker** (default: Apple `AAPL`)

## Requirements

Install dependencies in Colab or your local environment:

```bash
pip install yfinance scikit-learn matplotlib pandas numpy
```
````

## Project Workflow

1. **Download data** (last 5 years of Apple stock by default):

   ```python
   df = yf.download("AAPL", period="5y")
   ```

2. **Prepare features & labels**

   - Input: today’s closing price
   - Target: tomorrow’s closing price

3. **Train the model** with `LinearRegression`

4. **Evaluate & visualize** predictions:

   ```python
   plt.plot(y_test.values, label="Actual Price")
   plt.plot(predictions, label="Predicted Price")
   plt.legend()
   plt.show()
   ```

5. **Predict next day’s price**:

   ```python
   latest_price = df["Close"].iloc[-1].item()
   predicted_next = model.predict([[latest_price]]).item()
   print(f"Latest Price: {latest_price:.2f}, Predicted Next Day: {predicted_next:.2f}")
   ```

## Customization

To change the stock, replace `"AAPL"` with another ticker:

```python
df = yf.download("TSLA", period="5y")   # Tesla
```

---

## ⚠️ Disclaimer

This is an **educational project** only.
The model is very simple and **not suitable for real-world trading**.
Stock prices are influenced by many factors not captured here (news, economy, sentiment, etc.).
