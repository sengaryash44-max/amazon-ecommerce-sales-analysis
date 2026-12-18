# amazon-ecommerce-sales-analysis
An end-to-end Exploratory Data Analysis (EDA) and business intelligence project using Python to uncover revenue drivers, margin leaks, regional performance, seasonal demand patterns, and shipping insights from Amazon retail transactions[cite: 1].

---

## 📌 Project Overview & Objectives
This analysis examines multi-regional transactional data across **2019–2022** (3,200 cleaned records after dropping missing values) to answer 15 key business questions across five areas:
- **Revenue & Profitability Optimization:** Identify top-performing categories and SKUs alongside low-margin or loss-making areas.
- **Geographic Market Performance:** Evaluate sales and net profit across Country, State, and City levels.
- **Temporal & Seasonal Trends:** Track monthly and cyclical revenue fluctuations.
- **Logistics & Fulfillment Efficiency:** Assess shipping durations (`Ship Time`) and potential fulfillment bottlenecks.
- **Customer Purchasing Behavior:** Analyze order frequency, basket size, and customer concentration[cite: 1].

---

## 📊 Key Metrics
| Metric | Value |
| :--- | :--- |
| **Total Sales** | ~$725,338 |
| **Total Profit** | ~$108,375 |
| **Overall Profit Margin** | 14.9% |
| **Total Quantity Sold** | 12,255 units |[cite: 1]

---

## 🔍 Key Insights
- **Top Product by Volume:** *Staples* led significantly with **216 units sold**, far ahead of the next product (32 units).
- **Most Profitable Category:** *Copiers* generated the highest net profit (**~$19.3K**).
- **Regional Leaders & Margin Leaks:** *California* led in both sales and profit, while *Arizona*, *Colorado*, and *Oregon* operated at a net loss[cite: 1].

---

## 🛠️ Tools & Technologies
- **Language:** Python
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn
- **Environment:** Jupyter Notebook[cite: 1]

---

## 📂 Project Structure
```text
├── data/
│   └── amazon_sales.xlsx                    # Dataset (if publicly shared)
├── Amazon_Sales_Analysis_With_Charts.ipynb  # Main Jupyter Notebook with visualizations
├── requirements.txt                         # Project dependencies
└── README.md                                # Project documentation
```[cite: 1]

---

## 🚀 How to Run Locally
1. **Clone the repository:**
   ```bash
   git clone [https://github.com/sengaryash44-max/amazon-ecommerce-sales-analysis.git](https://github.com/sengaryash44-max/amazon-ecommerce-sales-analysis.git)
   cd amazon-ecommerce-sales-analysis
