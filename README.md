# 📱 Mobile Data Analysis & Exploratory Data Analysis (EDA)

## 🚀 Project Overview
This project performs comprehensive **Exploratory Data Analysis (EDA)** on a mobile dataset to uncover key patterns, relationships, and pricing drivers across different smartphone brands and specifications.

The dataset used in this project was **collected through web scraping from Flipkart**, ensuring real-world, up-to-date mobile specifications for analysis.

The analysis focuses on understanding how features like **RAM, storage (ROM), camera quality, and battery capacity** influence mobile pricing in the market.

---

## 🎯 Objectives
- Perform **data collection using web scraping**
- Perform **data cleaning and preprocessing**
- Conduct **univariate, bivariate, and correlation analysis**
- Identify **key drivers of mobile price**
- Analyze **brand distribution and market presence**
- Generate **insightful visualizations for decision-making**

---

## 📂 Dataset Summary
- Total Records: **204 mobiles**
- Data Source: **Web Scraped Dataset**
- Features include:
  - Brand
  - Price
  - RAM
  - ROM (Storage)
  - Camera (Front & Rear)
  - Battery Capacity

---

## 📊 Key Insights (From EDA)

### 🔝 Top Mobile Brands (by count)
- Samsung — 56 devices  
- Oppo — 46 devices  
- Vivo — 40 devices  
- Realme — 34 devices  
- Redmi — 26 devices  

👉 Insight: **Samsung dominates the dataset**, indicating strong market presence.

---

### 💰 Price Distribution
- Average Price: **₹26,455**
- Median Price: **₹19,999**
- Price Range: **₹10,349 – ₹109,999**
- Standard Deviation: **₹20,003**

👉 Insight:
- Market is **right-skewed** due to premium devices  
- Majority of phones fall in the **mid-range segment (~₹15K–₹30K)**  

---

### 🔗 Feature Correlation with Price
| Feature          | Correlation |
|-----------------|------------|
| RAM             | **0.70**   |
| ROM (Storage)   | **0.60**   |
| Back Camera MP  | 0.38       |
| Front Camera    | 0.31       |
| Battery         | 0.21       |

👉 Insights:
- 📈 **RAM is the strongest predictor of price**
- 💾 Storage (ROM) has significant influence
- 📸 Camera contributes moderately
- 🔋 Battery has relatively lower impact

---

## 🛠️ Tech Stack
- **Python**
- **Pandas**
- **NumPy**
- **Matplotlib & Seaborn**
- **Jupyter Notebook**
- **BeautifulSoup / Requests** (for Web Scraping)

---

## 🔍 Key Steps Performed

### 1. Data Collection
- Collected mobile data using **web scraping techniques**
- Extracted structured information from online sources

### 2. Data Cleaning
- Removed missing values and inconsistencies
- Standardized feature formats

### 3. Exploratory Data Analysis
- Distribution analysis
- Correlation heatmaps
- Feature relationship analysis

### 4. Outlier Detection
- Applied **IQR method** to identify extreme values

### 5. Feature Importance Analysis
- Evaluated relationships using correlation metrics

---

## 📉 Visualizations Included
- Distribution plots
- Box plots (outlier detection)
- Correlation heatmap
- Feature relationship plots

---

## 🧠 Business Impact
- Helps consumers choose **value-for-money smartphones**
- Assists companies in **pricing strategy optimization**
- Identifies **high-impact features for product design**

---

## 📁 Project Structure
---

## 📈 Future Improvements
Build Machine Learning model for price prediction (XGBoost)
Apply feature engineering & selection
Deploy as Streamlit dashboard
Perform advanced statistical analysis

---

## 🤝 Contribution

Contributions are welcome. Feel free to fork the repo and submit a pull request.

---

## 📬 Contact

For queries or collaboration:

* LinkedIn: https://www.linkedin.com/in/khethan-kalluru-7723aa376/
* Email: khethankalluru05@gmail.com

---

## ⭐ If you found this useful

Give this repo a star ⭐ — it helps visibility!
