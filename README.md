\# 📊 Superstore Sales Analysis



\## 🎯 Business Question

Which product categories and sub-categories actually drive profit — and where is the business losing money?



\## 🛠️ Tools Used

\- \*\*Python 3.12\*\* — analysis language

\- \*\*pandas\*\* — data cleaning \& aggregation

\- \*\*matplotlib / seaborn\*\* — visualization

\- \*\*Jupyter Notebook\*\* — analysis environment



\## 📈 Key Findings



\### 1. Technology leads in sales — Office Supplies leads in margin

| Category | Sales | Profit Margin |

|----------|-------|---------------|

| Technology | $836,154 | 17.4% |

| Office Supplies | $719,047 | 17.0% |

| Furniture | $741,999 | \*\*2.5%\*\* |



!\[Sales by Category](sales\_by\_category.png)



\### 2. Furniture is a revenue trap

Furniture is the #2 category by sales ($742K) but has a \*\*2.5% profit margin\*\* — 7× lower than Technology. 

The cause: Furniture receives the \*\*highest average discount (17.4%)\*\* of any category.



\### 3. Three sub-categories are actively losing money

| Sub-Category | Total Profit |

|--------------|--------------|

| Tables | \*\*-$17,725\*\* |

| Bookcases | \*\*-$3,473\*\* |

| Supplies | \*\*-$1,189\*\* |



!\[Profit by Sub-Category](profit\_by\_subcategory.png)



\## 💡 Recommendation

Cut discount depth on \*\*Tables\*\* and \*\*Bookcases\*\*. Furniture's revenue is real, but the current pricing strategy is destroying margin on these two sub-categories.



\## 📂 Project Structure

data-analytics-projects/

├── 01\_data\_loading.ipynb      # Analysis notebook

├── Sample - Superstore.csv    # Raw dataset (Kaggle)

├── sales\_by\_category.png      # Chart 1

├── profit\_by\_subcategory.png  # Chart 2

└── requirements.txt           # Python dependencies



\## ▶️ Reproduce

```bash

pip install -r requirements.txt

jupyter notebook

---

## 🤖 Machine Learning: Sales Forecasting

### Goal
Predict daily sales for the next 30 days using historical order data (1,237 days).

### Approach
- Aggregated 9,994 order records into daily sales totals
- Built a **Linear Regression** model (scikit-learn) using day-index as feature
- Forecasted the next 30 days and visualized actual vs. predicted trend

### Results
- **Predicted 30-day total:** $76,835 (~$2,561/day average)
- **Trend direction:** Upward — daily sales growing over time

![Sales Forecast](sales_forecast.png)

### Limitation (honest note)
Linear regression captures the **general growth trend** but ignores **seasonality** (Q4 holiday spikes, promotions). A production model would use SARIMA or Prophet to capture seasonal patterns.

---

## 🗄️ SQL Analysis

Loaded the 9,994-row dataset into a local **SQLite** database and ran business queries using SQL.

### Skills Demonstrated
- `SELECT`, `WHERE`, `GROUP BY`, `ORDER BY`
- `JOIN` (multi-table analysis with sales targets)
- `CASE WHEN` (conditional business logic)

### Key SQL Findings
| Region | Total Sales | Profit | Margin | Status |
|--------|-------------|--------|--------|--------|
| West | $725K | $108K | 14.9% | ✅ Healthy |
| East | $679K | $91.5K | 13.5% | ✅ Healthy |
| South | $392K | $46.7K | 11.9% | ⚠️ Watch |
| Central | $501K | $39.7K | **7.9%** | ❌ Needs Attention |

**Insight:** South missed its $450K sales target by $58K; Central missed its $550K target by $49K **and** has the lowest profit margin. Central needs both a volume push and a margin fix.


---

## 📊 Power BI Dashboard

Built an interactive sales dashboard in **Power BI Desktop** using the same Superstore dataset.

![Dashboard Screenshot](dashboard_screenshot.png)

### Features
- **3 KPI Cards**: Total Sales ($2.30M), Total Profit ($286.40K), Total Orders (9,994)
- **Clustered Bar Chart**: Profit by Region
- **Clustered Column Chart**: Sales by Category
- **Slicer**: Interactive Region filter

### File
- `Superstore_Dashboard.pbix` — Power BI Desktop project file

