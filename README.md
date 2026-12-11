# Global Superstore Sales & Profitability Analysis (2011–2014)

Exploratory data analysis (EDA) and retail performance reporting on a **51,290-row** global superstore dataset covering orders from **2011 to 2014** across sales, profit, discounting, shipping, and regional/category breakdowns.

## Dataset Overview

- **Records & Features:** `51,290` order line items across `24` columns (`Row ID`, `Order ID`, `Order Date`, `Ship Date`, `Ship Mode`, `Customer ID`, `Customer Name`, `Segment`, `City`, `State`, `Country`, `Postal Code`, `Market`, `Region`, `Product ID`, `Category`, `Sub-Category`, `Product Name`, `Sales`, `Quantity`, `Discount`, `Profit`, `Shipping Cost`, and `Order Priority`).
- **Time Span:** January 1, 2011 – December 31, 2014.
- **Scale:** `$12.64M` total sales, `$1.47M` total profit, and `178,312` total units sold across `7` markets (`APAC`, `EU`, `US`, `LATAM`, `EMEA`, `Africa`, `Canada`) and `3` categories (`Technology`, `Office Supplies`, `Furniture`).
- **Data Quality Notes:** `0` duplicate rows; `Postal Code` is populated for US records (`9,994` non-null) and null elsewhere (`41,296` missing). Date columns require consistent `datetime` parsing.

## Key Analyses & Questions

- **Revenue & Profit Drivers:** Compare sales and profit margins across `Category`, `Sub-Category`, `Market`, `Region`, and customer `Segment`.
- **Discount vs. Profit Impact:** Examine how discounting affects profitability and identify high-loss transactions.
- **Shipping & Order Priority:** Analyze `Ship Mode`, `Order Priority`, shipping costs, and delivery lead times (`Ship Date - Order Date`).
- **Trends Over Time:** Track monthly/yearly sales and profit trajectories from 2011 to 2014.

## Project Structure

```text
├── data/
│   └── superstore_dataset.csv
├── notebooks/ # or scripts/
│   └── eda_superstore.ipynb
└── README.md
