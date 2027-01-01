# Noted Deals Open US Online Retail Pricing Datasets

Open tables on US online deals from [Noted Deals](https://noteddeals.com/data), free to reuse under **CC BY 4.0**.

- **Reports, charts and method:** https://noteddeals.com/data
- **DOI:** https://doi.org/10.5281/zenodo.25576476

## 1. Did waiting past Black Friday 2026 pay off?

**File:** `data/after-black-friday-2026.csv` · **Report:** https://noteddeals.com/data/after-black-friday-2026 · **Period:** 2026-11-20 to 2026-12-31

Of 272 products on sale in Black Friday week 2026 and again by December 31, 24% were cheaper, 60% the same and 16% more.

Products Noted Deals posted at a plain price from November 20 to November 30, 2026 and again from December 1 to December 31, 2026: for each product category, how many had a lower, the same (within 1%) or a higher lowest price after Cyber Monday, with the median drop and rise. 272 of the 2,190 products posted that week came back. From our own posted prices, not Amazon's price history.

| Column | What it holds |
|---|---|
| `category` | Product category; the first row counts all of them |
| `products_in_both_periods` | Products in both periods |
| `lower` | Products more than 1% cheaper in the second period |
| `same` | Products within 1% of the first period's price |
| `higher` | Products more than 1% dearer in the second period |
| `share_lower_pct` | Share lower, in percent |
| `share_same_pct` | Share same, in percent |
| `share_higher_pct` | Share higher, in percent |
| `median_drop_pct` | Median drop, in percent |
| `median_rise_pct` | Median rise, in percent |
| `products_in_black_friday_week` | Products posted at a plain price in Black Friday week, back or not (first row only) |

## 2. Black Friday 2026 against October: the prices we posted

**File:** `data/black-friday-2026.csv` · **Report:** https://noteddeals.com/data/black-friday-2026 · **Period:** 2026-10-13 to 2026-11-30

Products we posted from October 13 to October 31, 2026 and again in Black Friday week: 72% were lower, 4% higher. By category, from our own posted prices.

Products Noted Deals posted from October 13 to October 31, 2026 and again from November 20 to November 30, 2026: for each product category, how many had a lower, the same (within 1%) or a higher lowest price in Black Friday week than in October, and the median change. Compared like with like (a plain price against a plain price). From our own posted prices, not Amazon's price history.

| Column | What it holds |
|---|---|
| `category` | Product category; the first row counts all of them |
| `products` | Products |
| `lower` | Products more than 1% cheaper in the second period |
| `same` | Products within 1% of the first period's price |
| `higher` | Products more than 1% dearer in the second period |
| `share_lower_pct` | Share lower, in percent |
| `share_same_pct` | Share same, in percent |
| `share_higher_pct` | Share higher, in percent |
| `median_change_pct` | Median change, in percent |

## 3. How often a deal comes back

**File:** `data/repeat-price-drops.csv` · **Report:** https://noteddeals.com/data/repeat-price-drops · **Period:** 2026-10-13 to 2026-12-28

Of 7,806 deals we posted, 20% came back within 30 days and 4% within 7. How often the price was lower, by category, from our own posts.

For every deal Noted Deals posted from October 13 to November 27, 2026: the share of products we posted again within 7 and within 30 days (the price reached the same way), and of those, the share that came back at a lower, the same or a higher price, with the median number of days until the next post. One row per product category and one for all categories. From our own posted prices, not Amazon's price history.

| Column | What it holds |
|---|---|
| `category` | Product category; the first row counts all of them |
| `deals_posted` | Deals posted |
| `posted_again_within_7_days` | Posted again within 7 days |
| `posted_again_within_30_days` | Posted again within 30 days |
| `share_within_7_days_pct` | Share within 7 days, in percent |
| `share_within_30_days_pct` | Share within 30 days, in percent |
| `came_back_lower` | Came back lower |
| `came_back_same` | Came back same |
| `came_back_higher` | Came back higher |
| `median_days_to_next_post` | Median days between a deal and the next one on the same product |

## 4. How long a deal lasts

**File:** `data/how-long-deals-last.csv` · **Report:** https://noteddeals.com/data/how-long-deals-last · **Period:** 2026-12-08 to 2026-12-28

We followed 938 price drops for 7 days each: 18% ended within a day, 32% within 3 days. By category, from our own posts.

For every plain price drop Noted Deals posted from December 8 to December 20, 2026: the share that had ended within 1, 3 and 7 days, and the share still up after 7 days. One row per product category and one for all categories. From our own posts and the checks we make on them, not Amazon's price history.

| Column | What it holds |
|---|---|
| `category` | Product category; the first row counts all of them |
| `price_drops` | Price drops |
| `ended_within_1_day` | Ended within 1 day |
| `ended_within_3_days` | Ended within 3 days |
| `ended_within_7_days` | Ended within 7 days |
| `still_up_after_7_days` | Still up after 7 days |
| `share_1_day_pct` | Share 1 day, in percent |
| `share_3_days_pct` | Share 3 days, in percent |
| `share_7_days_pct` | Share 7 days, in percent |

## 5. How often each brand goes on sale

**File:** `data/how-often-brands-go-on-sale.csv` · **Report:** https://noteddeals.com/data/how-often-brands-go-on-sale · **Period:** 2026-10-13 to 2026-12-28

We posted a new LEGO deal on 73 of 76 days. The same count for 37 brands, and how often a deal on the same product came back.

For each brand with at least 30 deals Noted Deals posted from October 13 to December 27, 2026: the number of days with a new deal, the deals and products posted, and the share of deals whose product we posted again within 30 days. From our own posts of Amazon deals, not Amazon's price history: lowest counts, since a deal we didn't post is missing.

| Column | What it holds |
|---|---|
| `brand` | Brand |
| `days_with_a_new_deal` | Days with a new deal |
| `days_counted` | Days in the window |
| `deals_posted` | Deals posted |
| `products_posted` | Products posted |
| `deals_followed_30_days` | Deals at least 30 days old, so their 30 days are over |
| `posted_again_within_30_days` | Posted again within 30 days |
| `share_within_30_days_pct` | Share within 30 days, in percent |

## Limits

These are the prices we posted, not a complete price history of any store. Each report's page says how it counts and what it leaves out. We earn a commission when readers buy through links on our site; nobody pays to be in the data.

## Citation

> Kaya, E. (2027). *Noted Deals Open US Online Retail Pricing Datasets*. Noted Deals. https://noteddeals.com/data. https://doi.org/10.5281/zenodo.25576476
