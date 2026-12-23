# Noted Deals Open Pricing Datasets (US, 2026)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25576476.svg)](https://doi.org/10.5281/zenodo.25576476)

Open, aggregated CSV datasets measuring US online deal patterns from [Noted Deals](https://noteddeals.com/data), licensed under **CC BY 4.0**.

- **Live reports & methodology:** https://noteddeals.com/data
- **Repeat price drops (updated weekly):** https://noteddeals.com/data/repeat-price-drops
- **Black Friday 2026 vs. October (final):** https://noteddeals.com/data/black-friday-2026
- **Interactive wait-or-buy calculator:** https://noteddeals.com/tools/deal-wait-calculator
- **Zenodo archive (permanent DOI):** https://doi.org/10.5281/zenodo.25576476
- **Kaggle mirror & starter EDA notebook:** [Dataset](https://www.kaggle.com/datasets/noteddeals/us-deal-repeat-rates-and-black-friday-2026-pricing) · [Public EDA Notebook](https://www.kaggle.com/code/noteddeals/us-deal-repeat-rates-black-friday-2026-eda)

## Datasets Included

### 1. `data/repeat-price-drops.csv` — How Often Online Deals Come Back Within 30 Days
- **Coverage:** 6,651 deals posted on Noted Deals from Oct 13 to Nov 20, 2026 (updated Dec 21, 2026), tracked for 30 days after each post.
- **Key findings:**
  - **23%** (1,553) returned within 30 days; **5%** (351) within 7 days.
  - Of returning products: **36%** came back lower (median drop 10%), **58%** came back at the same price (±1%), and **6%** came back higher.
  - Median time until the next posted deal: **11 days**.
  - Highest repeat categories: **Gaming & Media (44%)**, **Kids & Toys (41%)**, **Tools & DIY (33%)**, **Tech & Electronics (25%)**.

| Column | Description |
|---|---|
| `category` | Product category (`All categories` is the aggregate row) |
| `deals_posted` | Total deals posted in the observation window |
| `posted_again_within_7_days` | Count of products posted again within 7 days |
| `posted_again_within_30_days` | Count of products posted again within 30 days |
| `share_within_7_days_pct` | Percentage returning within 7 days |
| `share_within_30_days_pct` | Percentage returning within 30 days |
| `came_back_lower` | Count returning >1% lower than initial posted price |
| `came_back_same` | Count returning within ±1% of initial posted price |
| `came_back_higher` | Count returning >1% higher than initial posted price |
| `median_days_to_next_post` | Median days between initial post and repeat post |

### 2. `data/black-friday-2026.csv` — Black Friday 2026 vs. October Pricing
- **Coverage:** 175 products posted on Noted Deals in both Oct 13–31, 2026 and Black Friday week through Cyber Monday (Nov 20–30, 2026), comparing like-for-like price terms (plain price vs. plain price; coupon vs. coupon).
- **Key findings:**
  - **73%** (127) were lower during Black Friday week; **23%** (40) were the same (±1%); **5%** (8) were higher.
  - Overall median price change: **−5.8%** (−9% median drop among items that went lower).
  - Tech & Electronics (**91%** lower, median −5.2%) and Gaming & Media (**87%** lower, median −15.6%) saw the strongest reductions; Books & Media (**45%** lower, median 0.0%) saw the smallest.

| Column | Description |
|---|---|
| `category` | Product category (`All categories` is the aggregate row) |
| `products` | Products posted in both October and Black Friday week on matching terms |
| `lower` | Count with lowest Black Friday price >1% below lowest October price |
| `same` | Count within ±1% between both periods |
| `higher` | Count with lowest Black Friday price >1% above lowest October price |
| `share_lower_pct` | Percentage lower in Black Friday week |
| `share_same_pct` | Percentage unchanged (±1%) |
| `share_higher_pct` | Percentage higher in Black Friday week |
| `median_change_pct` | Median percentage price change from October to Black Friday week |

## Methodology & Limits
These figures reflect deals posted on [Noted Deals](https://noteddeals.com) and are **not** a complete historical record of all US retail or marketplace prices. Comparisons match identical offer terms (e.g. plain price drops compared only against plain price drops) and exclude multi-buy/resale mismatches. Full methodology is published on each report page.

## License & Citation
Licensed under **Creative Commons Attribution 4.0 International (CC BY 4.0)**. Free to use in journalism, research, and analysis with attribution:

> Kaya, E. (2026). *Noted Deals Open US Online Retail Pricing Datasets*. Noted Deals. https://noteddeals.com/data · DOI: https://doi.org/10.5281/zenodo.25576476
