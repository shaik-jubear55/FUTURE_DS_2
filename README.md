# Business Sales Performance Analytics (2026)
# Canada Retail / E-Commerce

## Project Structure

```
business-sales-analytics-2026/
├── data/
│   ├── generate_dataset.py       # Script to regenerate the dataset
│   └── sales_data_2026.csv       # The main dataset (1,000 rows)
├── notebooks/
│   ├── analysis.py               # Full pandas analysis with charts
│   └── charts/                   # Auto-generated chart images
│       ├── 01_monthly_revenue_trend.png
│       ├── 02_top10_products.png
│       ├── 03_category_revenue_profit.png
│       ├── 04_region_performance.png
│       └── 05_profit_margin_analysis.png
├── dashboard/
│   └── PowerBI_Dashboard_Guide.md  # Step-by-step Power BI guide
├── src/
│   └── utils.py                  # Reusable helper functions
├── requirements.txt              # Python dependencies
└── README.md                     # This file
```

## Quick Start

### 1. Install dependencies
```bash
pip install -r requirements.txt
```

### 2. Generate the dataset
```bash
python data/generate_dataset.py
```

### 3. Run the analysis
```bash
python notebooks/analysis.py
```

## Dataset Overview

| Column | Type | Description |
|---|---|---|
| Order_ID | string | Unique order identifier (ORD-2026-XXXXX) |
| Order_Date | date | Order date in YYYY-MM-DD format |
| Product_Name | string | Name of the product sold |
| Category | string | Product category (Electronics, Furniture, etc.) |
| Region | string | Canadian province |
| Quantity | integer | Number of units ordered |
| Unit_Price | float | Price per unit in CAD |
| Revenue | float | Quantity × Unit_Price × seasonal factor |
| Cost | float | Cost of goods sold |
| Profit | float | Revenue − Cost |

## Key Business Metrics (H1 2026)

| Metric | Value |
|---|---|
| Total Orders | 1,000 |
| Total Revenue | ~CAD 445,000 |
| Total Profit | ~CAD 254,000 |
| Average Profit Margin | ~57% |
| Date Range | Jan 2026 – Jun 2026 |

## Tech Stack

- **Python 3.10+** — Data generation & analysis
- **pandas** — Data manipulation
- **matplotlib / seaborn** — Visualisation
- **Power BI Desktop** — Dashboard (see `dashboard/` guide)

## Author

Built as a portfolio project demonstrating end-to-end data analytics for a Canadian retail business.

---
*Data is synthetically generated for demonstration purposes only.*
