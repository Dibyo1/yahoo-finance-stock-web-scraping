# 📈 Yahoo Finance Stock Data Web Scraping & Cleaning

## 📌 Project Overview

This project demonstrates an end-to-end data collection and cleaning workflow using **Python, Selenium, Pandas, and Yahoo Finance**.

The project scrapes stock market data from Yahoo Finance, stores the raw data, performs data cleaning and transformation, and exports a structured dataset ready for further analysis.

---

## 🚀 Project Workflow

Yahoo Finance Website  
⬇  
Selenium Web Scraping  
⬇  
Raw Stock Dataset  
⬇  
Data Cleaning with Pandas  
⬇  
Data Transformation  
⬇  
Cleaned Stock Dataset  

---

## 🛠️ Technologies Used

- Python
- Selenium
- Undetected ChromeDriver
- Pandas
- NumPy
- Jupyter Notebook
- OpenPyXL

---

## 📊 Data Collected

The scraper collects the following stock information:

| Column | Description |
|---|---|
| Symbol | Stock ticker symbol |
| Name | Company name |
| Price_USD | Current stock price |
| Change | Daily price change |
| Change % | Daily percentage change |
| Volume | Trading volume |
| Avg Volume(3M) | Average trading volume over 3 months |
| Market Cap | Company market capitalization |
| P/E Ratio | Price-to-Earnings ratio |
| 52 Wk Change % | Stock performance over the previous 52 weeks |

---

## 🧹 Data Cleaning Process

The following cleaning operations were performed:

- Removed unnecessary characters such as `%`, `+`, and `M`
- Converted numeric columns to appropriate data types
- Converted market capitalization from trillions to billions
- Handled missing P/E Ratio values represented as `--`
- Removed commas from numeric values
- Renamed columns for improved readability
- Exported a clean and structured dataset

---

## 📁 Project Structure

```text
yahoo-finance-stock-web-scraping/
│
├── notebooks/
│   ├── 01_yahoo_finance_scraping.ipynb
│   └── 02_data_cleaning.ipynb
│
├── data/
│   ├── raw/
│   │   └── yahoo_finance_raw.xlsx
│   │
│   └── processed/
│       └── yahoo_finance_cleaned.xlsx
│
├── README.md
├── requirements.txt
└── .gitignore