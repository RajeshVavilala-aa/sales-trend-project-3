# Customer Churn & Sales Trend Analysis (2026 E-Commerce Dataset)

InternCircle **Project 03** — Data Science & AI track.

> **Data Source Disclosure:** This project uses a **simulated / generated dataset** (`data/ecommerce_orders_2026.csv`, `seed=2026`, `3,000` orders, `337` unique ordering customers across 2026 in INR) with documented assumptions. No real customer data was used.

![2026 E-Commerce Sales & Churn Overview](sales_overview_dashboard.png)

## Deliverables

| File | Description |
| :--- | :--- |
| `sales_trend_churn_project3.ipynb` | Executed Jupyter notebook (date features, MoM trends, pivot heatmap, Pareto curve, churn segments) |
| `sales_trend_churn_project3.html` | Exported standalone HTML report |
| `business_brief.md` | Standalone one-page executive brief (**Context, Key findings, Recommendations, Next steps**) |
| `data/ecommerce_orders_2026.csv` | Reproducible simulated 2026 transaction dataset (`3,000` rows) |
| `sales_overview_dashboard.png` | Combined 2×2 executive dashboard saved at **150 dpi** |
| `images/` | Individual high-resolution charts (`chart_1`–`chart_3`) + dashboard copy |
| `submission_summary.md` | Ready-to-paste InternCircle summary |

## Snapshot of Key Metrics

* **Total Revenue:** INR 1.46 Cr (`14,649,038`) across `3,000` orders and `337` unique customers
* **Peak vs. Trough Month:** **Nov (`INR 15.72L`)** vs. **Jan (`INR 9.28L`)** (`+69.5%`) | **Q4 Share:** `29.9%` (`+27.6%` QoQ)
* **Top Category:** **Electronics** (`55.7%` of revenue, `INR 81.54L`, AOV `INR 12,354`) | **Top Volume:** **Fashion** (`919` orders)
* **Pareto Concentration:** **Top 10% (`33` customers) = `45.4%`** of revenue; **Top 20% (`67`) = `62.7%`**
* **Churn Exposure (>60d inactive):** **`140` customers (`41.5%`)**, **`INR 21.27L` (`14.5%`)** historical revenue (incl. `5` top-20% buyers worth `INR 4.57L`)

## How to Run Locally

```bash
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook sales_trend_churn_project3.ipynb
```
