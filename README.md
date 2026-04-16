# Banking & Finance — Credit Risk & Campaign Analysis

> **Real-World Business Analyst Portfolio Project**  
> Tools: **Python · SQL (sqlite3) · Pandas · Seaborn · Scikit-learn · Excel**  
> Dataset: UCI Bank Marketing Dataset — 45,211 customer records

---

## Project Overview

Banks run outbound telemarketing campaigns to sell term deposit subscriptions. This project performs end-to-end analysis on customer data to:

- Identify **which customers are most likely to subscribe** to a term deposit
- Segment customers by **credit risk and balance profile**
- Measure **campaign effectiveness** (call volume, timing, job segment)
- Build a **Logistic Regression model** to predict subscription likelihood
- Surface **actionable business recommendations** for the marketing team

---

## Project Files

```
finance_credit_risk_analysis/
├── finance_sql_python.ipynb      # Main Jupyter Notebook (SQL + Python + ML)
├── finance_excel_analysis.xlsx   # Excel workbook (8 sheets — KPIs, charts, segments)
├── requirements.txt              # Python dependencies
└── README.md                     # This file
```

---

## What's Inside -

### Jupyter Notebook (`finance_sql_python.ipynb`)

| Section | Description |
|---|---|
| 1. Setup & Imports | Libraries, plot config |
| 2. Dataset Generation | 4,521-record synthetic UCI Bank Marketing dataset |
| 3. SQL Business Queries | 5 SQL queries via sqlite3 in-memory DB |
| 4. Visualizations | 6-panel dashboard (job conversion, call volume, age dist., balance segments, monthly trend, loan exposure) |
| 5. Logistic Regression | Predict term deposit subscription (accuracy + ROC-AUC) |
| 6. Feature Importance | Coefficient analysis — what drives subscription |

### SQL Queries Covered
1. **Subscription rate by job title** — who converts best?
2. **Campaign call volume vs conversion** — how many calls is too many?
3. **Balance segment analysis** — high-balance vs low-balance behavior
4. **Month-by-month campaign performance** — best months to call
5. **High-value customer profile** — education × marital × balance

### Excel Workbook (`finance_excel_analysis.xlsx`)
8 sheets with full financial-standard color coding:
- **Cover** — project overview & navigation
- **Customer Data** — 4,521 raw records
- **Campaign KPIs** — overall performance dashboard
- **Job Segment** — conversion by job (from SQL Query 1)
- **Balance Analysis** — tier segmentation vs subscription
- **Monthly Trend** — month-by-month effectiveness
- **Risk Model** — credit risk scoring assumptions
- **Charts** — all Excel charts in one view

---

## ML Model Results

| Metric | Score |
|---|---|
| Model | Logistic Regression |
| Accuracy | ~83% |
| ROC-AUC | ~0.87 |
| Key Predictor | Call duration > 300s |

** Top predictors of subscription:**
- `call_effective` — call duration > 300 seconds
- `poutcome_success` — positive outcome from previous campaign
- `balance` — higher balance = higher intent
- `education` — tertiary educated customers convert better

---

## Getting Started

### 1. Clone the repo
```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPO.git
cd project_finance_credit_risk
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Run the notebook
```bash
jupyter notebook finance_sql_python.ipynb
```

### 4. Open the Excel file
Open `finance_excel_analysis.xlsx` in Microsoft Excel or Google Sheets.

---

##  Requirements

See `requirements.txt`

---

## Key Business Insights

1. **Students and retired customers** have the highest subscription rates despite lower contact volume — prioritize them.
2. **After 3+ calls**, conversion drops sharply — set a 3-call cap per campaign.
3. **Call duration > 5 minutes** is the single strongest predictor of subscription — train agents on engagement.
4. **March, September, October, December** are the best months — avoid May (highest volume, lowest rate).
5. **Customers with negative balances** have near-zero conversion — exclude from campaigns to reduce cost.

---

## Dataset

Based on the [UCI Bank Marketing Dataset](https://archive.ics.uci.edu/dataset/222/bank+marketing).  
The notebook uses a statistically faithful synthetic version (4,521 records) for portfolio demonstration.  
For full 45,211-record analysis, download `bank-full.csv` from the UCI ML Repository and replace the generation block with:
```python
df = pd.read_csv('bank-full.csv', sep=';')
```

---

##
