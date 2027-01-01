# One-Page Business Brief: 2026 E-Commerce Sales & Customer Churn Analysis

**Prepared for:** Store Operations & Growth Leadership  
**Project:** InternCircle Project 03 — Data Science & AI  
**Data source note:** This analysis uses **simulated / generated transaction data** (`data/ecommerce_orders_2026.csv`, `seed=2026`, `3,000` orders, `337` unique ordering customers, Jan–Dec 2026, INR) designed to reflect realistic retail seasonality, category ticket differences, Pareto customer concentration, and late-year churn. No real customer data was used.

---

## Context

In 2026, total simulated revenue reached **INR 1.46 Cr (`INR 14,649,038`)** across **3,000 orders** and **337 ordering customers**. Management asked three practical questions: which months and categories drive revenue, how concentrated sales are among top buyers (and how many customers are slipping into churn), and what three focused actions should guide next quarter's budget.

## Key findings

* **Strong Q4 seasonality and mid-year dip:** Revenue peaked in **November (`INR 15.72L`)**—**69.5% higher** than the **January low (`INR 9.28L`)**—with **Q4 generating `29.9%` of annual revenue (`INR 43.77L`, `+27.6%` QoQ)**. Month-over-month growth jumped sharpest in **October (`+36.4%`)** and fell sharpest in **June (`-25.7%`)**.
* **Electronics dominates revenue; Fashion leads order volume:** **Electronics** delivered **55.7%** of annual revenue (`INR 81.54L`, average order value `INR 12,354`) on just `22.0%` of orders (`660`). **Fashion** generated the most orders (`919`, `30.6%`) at `18.2%` of revenue (`INR 26.68L`, AOV `INR 2,903`), followed by **Home & Kitchen** (`17.3%`), **Beauty & Care** (`5.5%`), and **Books** (`3.3%`).
* **Top-heavy customer base (Pareto effect):** The **top 10% (`33` customers)** generated **45.4%** of annual revenue, and the **top 20% (`67` customers)** generated **62.7%**.
* **Meaningful churn exposure:** As of 31 Dec 2026, **`140` customers (`41.5%`)** had not ordered in more than 60 days (`25` At Risk at 61–90 days; `115` Churned at 91+ days), representing **`INR 21.27L` (`14.5%`)** of historical annual revenue—including **`5` top-20% customers (`INR 4.57L`)**.
* **Geographic balance:** Revenue was spread across **West (`28.4%`)**, **South (`27.9%`)**, **North (`23.9%`)**, and **East (`19.8%`)**, with no single day of the week dominating order volume.

## Recommendations

1. **Protect the top 10% with a VIP retention program.** Give the `33` highest-spending customers (`45.4%` of revenue) priority fulfillment, early festive access, and Electronics upgrade bundles—and personally reach out to the **`5` top-20% buyers inactive >60 days (`INR 4.57L`)**.
2. **Smooth Q1 and June troughs while pre-stocking for Q4.** Launch targeted **Fashion + Home** bundle promotions in **January–February and June** (countering the `INR 9.28L` Jan low and `-25.7%` June drop), and lock in **Electronics inventory** before the **October–November festive surge (`+36.4%` MoM jump, `INR 15.72L` peak)**.
3. **Launch a tiered 60-day win-back campaign.** Prioritize the **`25` At-Risk customers (61–90 days inactive, `INR 5.38L`)** with personalized reminders and small incentives before they join the **`115` Churned buyers (`91+` days, `INR 15.89L`)**.

## Next steps

1. **Validate on live production data:** Re-run this notebook on real order, refund, and gross-margin data (since high-revenue categories like Electronics may carry thinner margins than Fashion or Beauty).
2. **Set up automated tracking:** Monitor monthly cohort retention, Electronics stock-outs, and rolling 60-day inactivity alerts inside a monthly BI dashboard.
3. **A/B test the win-back offer:** Test a small incentive vs. non-discounted product reminder on the `25` At-Risk buyers to measure incremental lift before scaling to all `140` inactive customers.
