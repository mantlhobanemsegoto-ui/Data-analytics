# Sizwe Coffee Capstone: Databricks SQL README

## 1. Purpose

This explains the Databricks SQL work completed for the Sizwe Coffee capstone. The SQL pipeline validates the source data, resolves data-quality issues, creates the Gold reporting layer, and prepares analysis views for Power BI.

The analysis covers:

- Source-table profiling and validation
- Primary-key and duplicate checks
- Relationship and unmatched-record testing
- FY2025 revenue control
- Clean customer-visit records
- Gold dimensions and fact tables
- Channel and product-line profitability
- Accounts receivable and collection performance
- Customer economic contribution
- R5 million Subscription venture case
- Power BI reporting views

---

## 2. Databricks Environment
SQL Notebooks created
-Create Gold db New book 2026-11-24 19_26_25
-Customer dimention new notebook 2026-11-24 19_28_00
-New notebook 2026-11-24 19_18_03
-Revenue controls new Note book 2026-11-24 19_18_03

### Source schema

```text
default
```

### Gold reporting schema
```
sizwe_gold
```

### Financial-year definitions

| Financial year | Start date | End date |
|---|---|---|
| FY2024 | 1 July 2023 | 30 June 2024 |
| FY2025 | 1 July 2024 | 30 June 2025 |

---

## 3. Source Tables

The following source tables were loaded into the `default` schema:

| Source table | Purpose |
|---|---|
| `default.sizwe_customers` | Customer, channel, segment, province, credit and assigned representative |
| `default.sizwe_products` | Product, product line, pack size, list price and unit cost |
| `default.sizwe_sales_orders` | Order header, customer, order date, delivery date and representative |
| `default.sizwe_sales_lines` | Order-line quantities, prices, discounts, revenue and cost of goods sold |
| `default.sizwe_ar_ledger` | Invoice, settlement, payment terms and accounts-receivable data |
| `default.sizwe_reps` | Sales representative and territory details |
| `default.sizwe_rep_visits` | Uploaded mixed table containing valid visit rows and unrelated records |
| `default.sizwe_purchase_orders` | Purchase-order data available for future operational analysis |
| `default.sizwe_stock_movements` | Stock movement data available for future inventory analysis |
| `default.sizwe_stock_on_hand` | Current stock-position data available for future capacity analysis |

---

## 4. Data-Quality Findings

### Core row counts

| Table | Validated rows |
|---|---:|
| Customers | 1,400 |
| Products | 23 |
| Sales orders | 48,144 |
| Sales lines | 168,172 |
| AR ledger | 48,144 |
| Representatives | 18 |
| Valid representative visits | 9,400 |

### Duplicate checks

The following business keys were tested and returned zero duplicates:

- Customers: `customer_id`
- Products: `sku`
- Sales orders: `order_id`
- Sales lines: `order_id + line_no`
- AR ledger: `invoice_no`
- Representatives: `rep_id`
- Clean representative visits: `visit_id`

### Join-integrity checks

All `168,172` sales lines matched successfully to:

- Sales orders through `order_id`
- Products through `sku`
- Customers through the order's `customer_id`

The remaining tested relationships also returned zero unmatched rows:

- Sales orders to representatives
- Customers to representatives
- AR ledger to customers
- Representative visits to customers
- Representative visits to representatives

---

## 5. Representative-Visit Data Fix

The uploaded `default.sizwe_rep_visits` table contained `57,618` rows, but only `9,400` valid visit records. The remaining rows contained unrelated order and vendor information.

A clean view was created and used throughout the analysis:

```sql
CREATE OR REPLACE VIEW default.vw_sizwe_rep_visits_clean AS
SELECT DISTINCT
    visit_id,
    rep_id,
    customer_id,
    visit_date,
    outcome
FROM default.sizwe_rep_visits
WHERE visit_id IS NOT NULL;
```

Validation result:

```text
Total rows:       9,400
Distinct visits:  9,400
Duplicate visits: 0
```

Do not use `default.sizwe_rep_visits` directly in the reporting layer. Use `default.vw_sizwe_rep_visits_clean` because I had to do data clean up.

---

## 6. Revenue Control

The main financial control validates FY2025 revenue for the period 1 July 2024 to 30 June 2025.

```sql
SELECT
    ROUND(SUM(l.line_revenue), 2) AS fy2025_revenue,
    CAST(480000023.35 AS DECIMAL(18,2)) AS expected_revenue,
    ROUND(SUM(l.line_revenue) - 480000023.35, 2) AS control_difference,
    CASE
        WHEN ROUND(SUM(l.line_revenue), 2) = 480000023.35
            THEN 'PASS'
        ELSE 'FAIL'
    END AS control_status
FROM default.sizwe_sales_lines l
JOIN default.sizwe_sales_orders o
    ON l.order_id = o.order_id
WHERE o.order_date BETWEEN DATE '2024-07-01' AND DATE '2025-06-30';
```

Expected result:

```text
FY2025 revenue:      R480,000,023.35
Control difference: R0.00
Control status:      PASS
```

This control must remain `PASS` after every transformation.

---

## 7. Gold Reporting Layer

The Gold schema was created with:

```sql
CREATE DATABASE IF NOT EXISTS sizwe_gold;
```

### Dimension tables

| Gold table | Grain | Source |
|---|---|---|
| `sizwe_gold.dim_customer` | One row per customer | `default.sizwe_customers` |
| `sizwe_gold.dim_product` | One row per SKU | `default.sizwe_products` |
| `sizwe_gold.dim_rep` | One row per representative | `default.sizwe_reps` |

### Fact tables

| Gold table | Grain | Source |
|---|---|---|
| `sizwe_gold.fact_sales` | One row per sales-order line | Sales lines joined to sales orders |
| `sizwe_gold.fact_ar` | One row per invoice | AR ledger |
| `sizwe_gold.fact_visits` | One row per valid customer visit | Clean visit view |

### Expected Gold row counts

| Gold object | Expected rows |
|---|---:|
| `dim_customer` | 1,400 |
| `dim_product` | 23 |
| `dim_rep` | 18 |
| `fact_sales` | 168,172 |
| `fact_ar` | 48,144 |
| `fact_visits` | 9,400 |

---

## 8. Key Calculated Fields

### Sales fact

The sales fact includes:

```text
Gross profit = line revenue - cost of goods sold
Gross margin % = gross profit / line revenue
Revenue before discount = units x unit price
Discount value = revenue before discount - line revenue
Delivery days = delivery date - order date
```

### Accounts-receivable fact

The AR fact includes:

```text
Outstanding = invoice amount - amount settled
Days to pay = settlement date - invoice date
Days late = settlement date - due date
Settlement status = Settled, Open, Partially settled or Other
```

The year-end reporting date used for FY2025 ageing is:

```text
30 June 2025
```

---

## 9. Power BI Analysis Views

The following views were created in `sizwe_gold`:

| View | Purpose |
|---|---|
| `vw_channel_performance` | Revenue, cost, gross profit, margin, discount, units, orders and customers by year and channel |
| `vw_product_mix` | Revenue, gross profit, margin and discount performance by year and product line |
| `vw_receivables_by_channel` | Invoiced amount, settled amount, outstanding balance and collection metrics by year and channel |
| `vw_customer_economics` | Customer-level economic contribution after receivables funding and representative-visit costs |
| `vw_venture_case` | Base-case three-year incremental revenue, contribution, operating cost and net benefit |
| `vw_investment_allocation` | Allocation of the proposed R5 million investment |

### CSV exports used in Power BI

```text
1_Channel_performance.csv
2_product_mix.csv
3_receivables_by_channel_FY24_FY25.csv
4_Customer_economics.csv
5_Customers.csv
6_receivable_details_FY2025.csv
7_sales_details.csv
8_venture_case.csv
9_investment_allocation.csv
```

Important: summary CSVs were used for Power BI headline totals where detailed query-result downloads were incomplete or truncated.

---

## 10. Accounts-Receivable Findings

Validated summary results:

| Measure | FY2025 result |
|---|---:|
| Total invoiced | R480.00M |
| Outstanding AR | R88.60M |
| Weighted days to pay | 59.5 days |
| Late invoice percentage | 42.1% |

### Channel detail

- Subscription outstanding: approximately `R0.75M`
- Wholesale outstanding: approximately `R87.85M`
- Wholesale holds approximately `99.2%` of FY2025 outstanding receivables.
- Wholesale weighted days to pay increased from approximately `57.1 days` in FY2024 to `83.5 days` in FY2025.
- Subscription remained close to four days.

---

## 11. Margin Findings

Validated company margins:

```text
FY2024 gross margin: 34.69%
FY2025 gross margin: 33.00%
Total decline:       1.69 percentage points
```

The Python decomposition reconciles the decline as:

| Driver | Percentage-point effect |
|---|---:|
| Product mix and volume | -1.70 |
| Price and discount | -0.02 |
| Unit cost | +0.03 |
| Total movement | -1.69 |

Main conclusion: product mix, rather than increased discounting or unit-cost inflation, caused almost the entire margin decline.

Bulk Commercial was the main driver:

```text
FY2025 Bulk Commercial revenue: approximately R161.5M
FY2025 Bulk Commercial gross margin: approximately 19.9%
```

---

## 12. Economic-Contribution Assumptions

Economic contribution was calculated as:

```text
Economic contribution
= Gross profit
- Receivables funding cost
- Representative-visit cost
```

Explicit model assumptions:

| Assumption | Value |
|---|---:|
| Annual receivables funding rate | 12% |
| Cost per representative visit | R750 |

These are scenario assumptions because actual treasury funding rates and fully absorbed visit costs were not provided in the source workbook.

Validated economic margins:

- Subscription: approximately `32.8%`
- Wholesale: approximately `29.2%`

---

## 13. R5 Million Venture Case

The proposed investment is directed to Subscription growth.

### Investment allocation

| Area | Amount | Share |
|---|---:|---:|
| Customer acquisition and retention | R2.2M | 44% |
| Fulfilment and technology | R1.3M | 26% |
| Working capital | R1.0M | 20% |
| Contingency reserve | R0.5M | 10% |
| **Total** | **R5.0M** | **100%** |

### Base-case assumptions

| Year | Incremental revenue | Economic margin | Fixed operating cost | Net benefit |
|---|---:|---:|---:|---:|
| Year 1 | R20.0M | 32.8% | R1.8M | R4.76M |
| Year 2 | R35.0M | 32.8% | R2.3M | R9.18M |
| Year 3 | R50.0M | 32.8% | R2.8M | R13.60M |

Three-year result:

```text
Incremental revenue: R105.00M
Net benefit:         R27.54M
Payback:             During Year 2
```

### Stage gates

- Economic margin must remain at or above `30%`.
- Customer-acquisition payback must be `9 months or less`.
- Release `R2.5M` for the pilot and release the remaining `R2.5M` only when Gate 2 is passed.

## 14. ERD 

Not all tables where used because analysis focused on Customers, Sales Orders, Sales Line, Products, AR Ledger and Date because these tables directly supported revenue, margin, discount, product, customer and payment analysis.
Reps and Rep Visits were retained in the ERD but excluded from the main analysis because representative activity was not required to explain the margin decline or outstanding receivables. Supplier, inventory, accounting and budget tables were also excluded because they fell outside the selected business questions. Listing Fees and Trade Promotions were excluded from Power BI because they could not be linked safely at sales-line level without risking duplicated values.


---
## 15. Final Control Checklist

- [x] FY2025 revenue equals `R480,000,023.35`.
- [x] Revenue control difference equals `R0.00`.
- [x] All sales relationships have zero unmatched rows.
- [x] Gold row counts match the validated source counts.
- [x] Clean representative visits total `9,400`.
- [x] FY2025 outstanding AR equals `R88,599,406.09`.
- [x] FY2024 gross margin equals approximately `34.69%`.
- [x] FY2025 gross margin equals approximately `33.00%`.
- [x] Margin decline reconciles to `-1.69 percentage points`.
- [x] R5 million investment allocation totals exactly `R5,000,000`.
- [x] Three-year venture net benefit equals `R27.54M`.
- [x] Payback is shown during Year 2.




