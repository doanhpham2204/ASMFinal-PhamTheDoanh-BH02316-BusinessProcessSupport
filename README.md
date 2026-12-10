# Business Process Support (Unit 17) – Final Assignment

**Student:** Pham The Doanh – BH02316  
**Repository:** ASMFinal-PhamTheDoanh-BH02316-BusinessProcessSupport
**Programme:** Pearson BTEC Level 5 HND in Computing
**Scenario:** Samsung Electronics – using data and data science to support supply-chain business processes

## Repository structure

```
asm1/                         Assignment 1 – Power BI
  BPS_PowerBI_Dashboard_PhamTheDoanh_BH02316.pbix   Power BI report (3 pages)
  BPS_PowerBI_Dashboard_PhamTheDoanh_BH02316.pdf    PDF export of the dashboards
  Udemy_Practice_Data.xlsx                          Source data used in Power BI
asm2/                         Assignment 2 – Data science solution (Python)
  3.4_rossmann_data_analysis.ipynb     Data collection, cleaning, feature engineering, EDA
  3.5_rossmann_sales_forecasting.ipynb Prophet forecasting, back-test, recommendations
input_data/rossmann_store_sales/       Kaggle Rossmann Store Sales data (train.zip = zipped train.csv, store.csv)
outputs/
  figures/            Charts produced by the notebooks
  code_screenshots/   Screenshots of code + results used in the report
  35_*.csv            Back-test metrics and 6-week forecasts
requirements.txt
```

## Power BI dashboards (Assignment 1)

| Page | Content |
|---|---|
| Sales Overview | KPI cards, sales & gross profit by country, items sold by colour, country matrix with YoY growth |
| Top Selling Products | Product table, sales by subcategory, Top 5 products monthly trend |
| Customer Insights & Sales Trend | Customers & average spend, monthly sales/profit trend, sales by age group, gender × marital status |

Slicers on every page: Order Year, Currency (DAX currency conversion), Country, Category.
Main DAX measures: `Total Sales`, `Gross Profit`, `Gross Margin %`, `Total Orders`, `Items Sold`, `Total Customers`, `Avg Sales per Customer`, `YoY Growth %`, `FX Rate`.

## Python data science solution (Assignment 2)

1. `3.4_rossmann_data_analysis.ipynb` – loads 1,017,209 daily store records, removes closed/zero-sales days, fixes missing values and data types, engineers features and explores the data.
2. `3.5_rossmann_sales_forecasting.ipynb` – trains Facebook Prophet (weekly + yearly seasonality, holidays, Promo and SchoolHoliday regressors), back-tests on the last 6 weeks and forecasts the next 6 weeks.

Key results: company-level MAPE **6.0%** vs **13.8%** for a weekday-average baseline (52% lower error); a promotion day adds about **2.5 M EUR** (+41%) company-wide.

### How to run

```bash
python -m venv venv
venv\Scripts\activate          # Windows  (source venv/bin/activate on macOS/Linux)
pip install -r requirements.txt
jupyter notebook
```

Run `3.4` first (it writes `outputs/sales_train_clean.csv`, ~100 MB, not stored in the repo), then `3.5`.

> Note: Prophet 1.1.6 requires pandas 2.x (it does not work with pandas 3).

## Data sources
- Rossmann Store Sales – Kaggle: https://www.kaggle.com/c/rossmann-store-sales
- Udemy Microsoft Power BI practice dataset (provided by the tutor)
