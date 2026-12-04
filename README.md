# 🛍️ E-commerce Sales Analysis

A Python and Pandas project that cleans raw e-commerce sales data and analyses revenue, product demand, category performance and city-wise sales. It finishes with a console KPI dashboard and Matplotlib charts.

## Overview

Raw sales exports often contain missing prices, negative quantities, bad dates and duplicate rows. This project cleans the data first, then answers the core business questions: which products and categories sell the most, which cities generate the most revenue and demand, and what the average order value is.

## Key Features & Workflow

**Data Cleaning**
- Converted `Price` to numeric and filled missing values with the median
- Filled missing `Quantity` with the median and replaced **negative quantities** with the median
- Filled missing `City` values with `"Unknown"`
- Parsed `Date` to datetime and back-filled invalid dates
- Removed duplicate rows

**Sales Analysis**
- Revenue per product (`Price × Quantity`), with the highest- and lowest-revenue products
- Total units sold per product
- Quantity (demand) and revenue by city
- Units sold by category, with the top and bottom category
- **Average Order Value (AOV)** = total revenue / unique orders

**Console Dashboard**
- Total revenue, total orders and total units sold
- Top and lowest products by units sold and by revenue
- Cities with the highest and lowest revenue and demand

**Visualisations (Matplotlib)**
- Units sold per product (bar)
- Revenue by city (bar)
- Revenue share by category (pie)
- Top 5 products by revenue (horizontal bar)

## Tech Stack

- **Language:** Python
- **Data:** Pandas, NumPy (Excel input through `openpyxl`)
- **Visualization:** Matplotlib
- **Other:** emoji

## Project Structure

```
E-commerse/
├── e-commerse.py   # Cleaning, analysis, dashboard & charts
└── README.md
```

> **Dataset:** the script reads `ecommerce_sales_dataset.xlsx`, which is not included in this repo. It expects these columns: `OrderID`, `Date`, `Product`, `Category`, `Price`, `Quantity`, `City`.

## How to Run Locally

```bash
git clone https://github.com/Sameer-achara/E-commerse.git
cd E-commerse
pip install pandas numpy matplotlib openpyxl emoji
```

Put your `ecommerce_sales_dataset.xlsx` in the project folder and update the `pd.read_excel(...)` path in `e-commerse.py`, then run:

```bash
python e-commerse.py
```

## Author

**Sameer Achara**
GitHub: https://github.com/Sameer-achara | LinkedIn: https://www.linkedin.com/in/sameer-achara-9a894b3ba
