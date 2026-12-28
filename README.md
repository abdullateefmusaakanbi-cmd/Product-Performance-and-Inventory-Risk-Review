# **Product Performance and Inventory Risk Review**

## Executive Summary

The analysis covers 100 beauty and personal care products across skincare, haircare, and cosmetics. The notebook records 46,099 units sold and approximately 577,604 in revenue.

Skincare leads in total recorded revenue and sales volume. Large differences between recorded revenue and the listed price multiplied by units sold warrant investigation before making financial decisions.

The immediate priorities are to verify revenue, review stock coverage for high-selling products, and improve replenishment planning.

## Category Performance

| Category | Products | Units sold | Recorded revenue | Revenue share |
| --- | --- | --- | --- | --- |
| Skincare | 40 | 20,731 | 241,628 | 41.8% |
| Haircare | 34 | 13,611 | 174,455 | 30.2% |
| Cosmetics | 26 | 11,757 | 161,521 | 28.0% |
| **Total** | **100** | **46,099** | **577,604** | **100%** |

Revenue is rounded to whole currency units. The notebook does not specify the currency or reporting period.

### Skincare leads sales

Skincare accounts for about 42% of recorded revenue and 45% of units sold. Protecting availability of its strongest products could help sustain sales. Cosmetics has the lowest total revenue but the fewest products, and its average recorded revenue per product is slightly higher than the other categories.

### Revenue needs verification

| Category | Recorded revenue | Listed price × units sold | Recorded share of calculated value |
| --- | --- | --- | --- |
| Skincare | 241,628 | 1,052,073 | 23.0% |
| Haircare | 174,455 | 632,896 | 27.6% |
| Cosmetics | 161,521 | 600,580 | 26.9% |
| **Total** | **577,604** | **2,285,549** | **25.3%** |

The difference is approximately 1.71 million currency units. This does not establish lost revenue. The calculation assumes all units sold at the listed price. Finance should reconcile invoices, discounts, returns, and reporting periods before using these figures for budgeting or profitability decisions.

### Inventory coverage deserves attention

| Category | Units sold | Recorded stock | Stock as a share of units sold |
| --- | --- | --- | --- |
| Skincare | 20,731 | 1,608 | 7.8% |
| Haircare | 13,611 | 1,644 | 12.1% |
| Cosmetics | 11,757 | 1,525 | 13.0% |

Skincare has the lowest stock-to-sales ratio. This suggests a need to review replenishment, although the ratio alone cannot establish stockout risk. Review recent daily sales, incoming deliveries, and stock at the individual product level.

### Pricing patterns are mixed

| Price group | Average price | Average units sold per product |
| --- | --- | --- |
| Lowest quarter | 9.33 | 474 |
| Lower-middle quarter | 34.79 | 397 |
| Upper-middle quarter | 64.94 | 472 |
| Highest quarter | 88.78 | 500 |

Higher-priced products do not consistently sell fewer units in this sample. Category and product differences may influence the result. Test targeted price changes on comparable products and track verified profit alongside sales volume.

### Supplier lead times vary

| Lead time | Products | Average stock | Average order quantity |
| --- | --- | --- | --- |
| 1–7 days | 21 | 54.3 | 44.8 |
| 8–14 days | 22 | 37.3 | 49.4 |
| 15–21 days | 23 | 41.2 | 48.9 |
| 22–30 days | 34 | 54.9 | 52.0 |

About one-third of products fall into the longest lead-time group. Earlier reorder triggers may help protect availability when demand increases unexpectedly.

## Current Position and Outlook

Skincare is the largest category by recorded revenue and volume. The notebook found no duplicate SKUs and no missing or zero units-sold values. Revenue discrepancies remain unresolved.

The notebook contains no dated sales history, so a reliable numerical forecast is unavailable. If skincare demand remains strong, replenishment pressure may increase. Long supplier lead times could make unexpected demand increases harder to manage. These are planning scenarios that should be checked against weekly sales and inventory movements.

## Recommended Action Plan

| Priority | Action | Suggested owner | Expected benefit |
| --- | --- | --- | --- |
| Urgent | Reconcile recorded revenue with transactions | Finance | More reliable financial reporting |
| High | Identify high-selling products with limited stock coverage | Inventory | Lower stockout risk |
| High | Set reorder points using demand and supplier lead times | Procurement | More dependable availability |
| Medium | Run controlled pricing tests | Commercial | Better pricing decisions |
| Medium | Build a weekly performance dashboard | Analytics | Earlier visibility into changes |

## Suggested Performance Measures

- **Verified revenue**: actual sales after applicable adjustments.
- **Gross profit margin**: revenue less verified cost of goods sold, divided by revenue.
- **Weekly units sold**: sales volume over time.
- **Days of stock remaining**: stock divided by recent daily sales.
- **Stockout rate**: how often products become unavailable.
- **Supplier delivery reliability**: proportion of deliveries arriving on time.

## Conclusion

Skincare is the portfolio's sales-volume leader. Verify revenue before making financial performance decisions, then prioritize product-level stock coverage and replenishment planning. The notebook's calculated profit measure does not use verified product costs and should not be treated as actual profit.

## Data Notes

The source is the supplied `report.ipynb` notebook and its saved query results. Figures reflect the available snapshot. Currency, reporting period, transaction details, and verified costs were not provided.
