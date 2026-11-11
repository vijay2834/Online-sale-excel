# 🛒 Online Retail: RFM Customer Segmentation

Segmenting **4,338 customers** of a UK online gift retailer by **Recency, Frequency and Monetary value**, using rule-based RFM scoring and K-Means clustering. Each segment comes with a recommended action.

📓 **Notebook:** [`notebooks/rfm_segmentation.ipynb`](notebooks/rfm_segmentation.ipynb) (executed, with outputs)

![Revenue trend](docs/revenue_trend.png)

## Headline findings

| | |
|---|---|
| Transactions analysed | 397,884 clean invoice lines (of 541,909 raw) |
| Revenue | £8.91M, Dec 2010 to Dec 2011 |
| **Champions** | **26% of customers → 66.5% of revenue** |
| At-risk revenue | £0.80M from 643 lapsed frequent buyers |
| Seasonality | Strong Q4 peak, with November the biggest month |

| RFM segment | Customers | Avg recency (days) | Avg orders | Revenue share |
|---|---|---|---|---|
| Champions | 1,139 | 13 | 10.0 | 66.5% |
| Loyal | 821 | 38 | 3.6 | 15.2% |
| At Risk | 643 | 153 | 3.4 | 9.0% |
| Hibernating | 1,065 | 218 | 1.1 | 5.8% |
| Needs Attention | 351 | 54 | 1.2 | 1.8% |
| New / Promising | 319 | 19 | 1.2 | 1.6% |

| Segments | K-Means clusters (k=4) |
|---|---|
| ![](docs/segments.png) | ![](docs/clusters.png) |

K-Means on log-scaled RFM finds the same structure: a 716-customer cluster with a median of 10 orders accounts for 65% of revenue. The silhouette score peaks at k=2 (0.43). I chose k=4 (0.34) because its segments are easier for marketing to act on.

## Recommended actions

- **Champions / Loyal:** loyalty perks, early access, referrals. Avoid blanket discounts.
- **At Risk:** personalised win-back campaign. This is the highest-ROI target (£0.8M historical spend).
- **New / Promising:** onboarding flow that nudges a second order within 30 days.
- **Hibernating:** low-cost seasonal reactivation timed for the Q4 peak.

## Data cleaning

- Removed 24.9% of rows with no `CustomerID`, 2.2% cancellations (`InvoiceNo` starting with `C`), and non-positive quantities and prices.

## Files

| File | Description |
|---|---|
| `Online Retail.xlsx/Online Retail.xlsx` | Full UCI Online Retail dataset (541,909 rows) |
| `Online_retail.csv` | 10,000-row sample for quick experiments |
| `notebooks/rfm_segmentation.ipynb` | Analysis |

**Source:** [UCI Machine Learning Repository: Online Retail](https://archive.ics.uci.edu/dataset/352/online+retail). **Tech:** Python · pandas · scikit-learn · seaborn
