# 📊 Superstore Sales Analysis

## 🎯 Business Question
Which product categories and sub-categories actually drive profit — and where is the business losing money?

## 🛠️ Tools Used
- **Python 3.12** — analysis language
- **pandas** — data cleaning & aggregation
- **matplotlib / seaborn** — visualization
- **scikit-learn** — machine learning
- **SQLite** — SQL analysis
- **Power BI** — interactive dashboard

## 📈 Key Findings

### 1. Technology leads in sales — Office Supplies leads in margin
| Category | Sales | Profit Margin |
|----------|-------|---------------|
| Technology | $836,154 | 17.4% |
| Office Supplies | $719,047 | 17.0% |
| Furniture | $741,999 | **2.5%** |

![Sales by Category](sales_by_category.png)

### 2. Furniture is a revenue trap
Furniture is the #2 category by sales ($742K) but has a **2.5% profit margin** — 7× lower than Technology. The cause: Furniture receives the **highest average discount (17.4%)** of any category.

### 3. Three sub-categories are actively losing money
| Sub-Category | Total Profit |
|--------------|--------------|
| Tables | **-$17,725** |
| Bookcases | **-$3,473** |
| Supplies | **-$1,189** |

![Profit by Sub-Category](profit_by_subcategory.png)

## 💡 Recommendation
Cut discount depth on **Tables** and **Bookcases**. Furniture's revenue is real, but the current pricing strategy is destroying margin on these two sub-categories.

## 📂 Project Structure