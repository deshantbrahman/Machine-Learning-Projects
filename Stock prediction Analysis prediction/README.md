# Stock-prediction-Analysis-prioject

## project Overview
This project focuses on analyzing Amazon (AMZN) stock market data using Python libraries for data analysis and visualization. The project includes data preprocessing, statistical analysis, and graphical representation of stock trends to understand market behavior and price movements.

The dataset contains stock-related attributes such as Open price, High price, Low price, Close price, Adjusted Close price, and Volume. :contentReference[oaicite:0]{index=0}

---

# Objective
- Analyze Amazon stock price trends
- Perform statistical analysis on stock data
- Visualize stock market patterns
- Identify market fluctuations using charts and graphs
- Understand stock behavior through data analysis techniques

---

# Technologies and Libraries Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Pandas DataReader

Libraries imported in the notebook include Pandas, NumPy, Matplotlib, Seaborn, and Pandas DataReader for stock data handling and visualization. :contentReference[oaicite:1]{index=1}

---

# Dataset Information
The dataset used is Amazon stock market data (`AMZN.csv`) containing:

- Date
- Open
- High
- Low
- Close
- Adjusted Close
- Volume

The dataset contains 251 rows and 7 columns of stock-related information. :contentReference[oaicite:2]{index=2}

---

# Project Workflow

## 1. Data Collection
The Amazon stock dataset was loaded using Pandas:

## 2. Data Preprocessing
The following preprocessing steps were performed:
- Checked missing values using `isnull()`
- Checked duplicate records using `duplicated()`
- Verified data types
- Cleaned and organized stock data

## 3. Exploratory Data Analysis (EDA)
Statistical analysis was performed using:

```python
AMZN.describe()
```

The analysis included:
- Mean stock price
- Maximum and minimum values
- Standard deviation
- Quartile analysis

# Data Visualization
Various graphs and plots were used to visualize stock market trends:
- Line charts
- Price trend analysis
- Volume analysis
- Distribution plots
- Time series visualization

Seaborn and Matplotlib libraries were used for visualization purposes. :contentReference[oaicite:6]{index=6}

---

# 📈 Key Findings
- Amazon stock prices showed continuous fluctuations over time.
- Trading volume varied significantly during different periods.
- High and low stock prices indicate market volatility.
- Statistical analysis helped understand stock performance patterns.

---

# Skills Learned
- Financial data analysis
- Data preprocessing
- Exploratory Data Analysis
- Data visualization
- Stock market trend analysis
- Python programming for analytics
#  Conclusion
This project demonstrates how Python can be used for stock market data analysis and visualization. Using Amazon stock data, various analytical techniques were applied to understand stock price behavior and market trends effectively.
# Author
**Deshant Brahman**
