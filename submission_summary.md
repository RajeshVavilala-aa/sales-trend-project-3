# Project 03 Submission Summary — Customer Churn & Sales Trend Analysis

**Data source note:** Simulated / generated 2026 e-commerce dataset (`data/ecommerce_orders_2026.csv`, `seed=2026`, `3,000` orders, `337` unique ordering customers, INR). No real customer data was used.

## Key Findings
- **Monthly Trend & Seasonality:** Total 2026 revenue reached **INR 1.46 Cr (`14,649,038`)**, peaking in **November (`INR 15.72L`)**—**69.5%** above the **January low (`INR 9.28L`)**—with **Q4 contributing 29.9%** (`INR 43.77L`, **`+27.6%` QoQ**), sharpest MoM growth in **October (`+36.4%`)**, and sharpest dip in **June (`-25.7%`)**.
- **Categories & Pivot Table:** **Electronics** leads revenue at **55.7%** (`INR 81.54L`, AOV `INR 12,354`, `660` orders), while **Fashion** leads order count (`919` orders, `18.2%` of revenue), followed by **Home & Kitchen** (`17.3%`), **Beauty & Care** (`5.5%`), and **Books** (`3.3%`).
- **Pareto & Churn Risk:** The **top 10% (`33` customers)** bring **45.4%** of revenue (**top 20% = 62.7%**), while **`140` customers (`41.5%`)** have been inactive >60 days (`25` At Risk + `115` Churned, **`INR 21.27L` / `14.5%`** historical revenue, including **`5` top-20% customers worth `INR 4.57L`**).

## Three Number-Backed Recommendations
1. **VIP Retention Program:** Protect the **top 10% (`33` customers, `45.4%` of revenue)** with priority fulfillment and early festive access, and personally re-engage the **`5` top-20% buyers inactive >60 days (`INR 4.57L`)**.
2. **Smooth Q1/June Slump & Pre-Stock Q4:** Run **Fashion + Home** bundle promos in **Jan–Feb and June** (offsetting the `INR 9.28L` Jan low and `-25.7%` June drop) and secure **Electronics (`55.7%` share)** stock before **Oct–Nov**.
3. **Tiered 60-Day Win-Back Campaign:** Prioritize the **`25` At-Risk customers (61–90 days inactive, `INR 5.38L`)** with A/B-tested reminders before they slip past 90 days into the **`115` Churned segment (`INR 15.89L`)**.
