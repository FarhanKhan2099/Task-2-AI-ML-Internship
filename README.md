## **Task 2: Stock Price Prediction (Linear Regression)**

### **Objective**

To forecast short-term stock price trends by applying a Linear Regression model to historical market data.

### **Data Acquisition**

* **Source:** Yahoo Finance API (`yfinance`).
* **Scope:** One year of daily trading metrics (Open, High, Low, Close, and Volume).
* **Target Variable:** Closing Price.

### **Technical Workflow**

1. **Preprocessing:** Feature selection and dataset splitting (Training/Testing).
2. **Modeling:** Implementation of a **Scikit-learn** Linear Regression algorithm.
3. **Evaluation:** Performance measured via ** Score** and visual trend comparison.

### **Key Results**

* **High Accuracy:** The model achieved an ** score of 96%**, indicating a strong fit for the historical data.
* **Trend Alignment:** Predicted values closely mirrored actual market movements, successfully capturing short-term momentum.
* **Limitations:** While effective for trend analysis, the model remains sensitive to external market volatility and non-linear fluctuations.

### **Conclusion**

Linear Regression serves as a robust baseline for short-term financial forecasting. While highly accurate for general trend identification, it is best utilized for academic or foundational analysis rather than high-frequency live trading due to its inability to account for sudden market shocks.

### **How to Run**

* Ensure an active internet connection to fetch real-time data.
* Open the Jupyter Notebook and execute cells in order.
