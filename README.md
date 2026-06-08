# 📊 DecodeLabs E-Commerce EDA — Corrected Dataset

An exploratory data analysis (EDA) workbook built on the DecodeLabs Phase 1 cleaned e-commerce dataset. This file extends the base dataset with computed analytics across five sheets: cleaned order data, summary statistics, monthly sales trends, product performance, and flagged outliers.

---

## 📁 File

`EDA_Corrected_Dataset.xlsx`

| Sheet | Description |
|---|---|
| `Cleaned_Data` | Main dataset with 1,200 orders and a derived `YearMonth` column |
| `Basic_Statistics` | Key descriptive statistics for Quantity, UnitPrice, and TotalPrice |
| `Monthly_Trends` | Aggregated monthly sales totals (Jan 2023 – Jun 2025) |
| `Product_Summary` | Order count and average order value per product |
| `Outliers` | 8 high-value orders flagged as statistical outliers |

---

## 📋 Dataset Overview

| Attribute | Value |
|---|---|
| Total Records | 1,200 |
| Total Columns | 15 (+ 1 derived) |
| Date Range | 2023-01-01 to 2025-06-30 |
| Unique Products | 7 |
| Months Covered | 30 |
| Outliers Flagged | 8 |

---

## 🧾 Columns — `Cleaned_Data` Sheet

| Column | Type | Description |
|---|---|---|
| `i` | String | Unique order identifier (e.g., `ORD200000`) |
| `Date` | Date | Order date (`YYYY-MM-DD`) |
| `CustomerID` | String | Unique customer identifier (e.g., `C72649`) |
| `Product` | String | Product purchased |
| `Quantity` | Integer | Units ordered |
| `UnitPrice` | Float | Price per unit (2 decimal places) |
| `ShippingAddress` | String | Delivery address |
| `PaymentMethod` | String | Payment method used |
| `OrderStatus` | String | Current order status |
| `TrackingNumber` | String | Unique shipment tracking number |
| `ItemsInCart` | Integer | Total items in cart at checkout |
| `CouponCode` | String | Coupon applied (`No Coupon` if none) |
| `ReferralSource` | String | Customer acquisition channel |
| `TotalPrice` | Float | Order total (`Quantity × UnitPrice`) |
| `YearMonth` | String | Derived period label (e.g., `2023-01`) for trend analysis |

---

## 📈 Basic Statistics

| Metric | Value |
|---|---|
| Total Orders | 1,200 |
| Mean Quantity | 2.95 |
| Median Quantity | 3.00 |
| Mean Unit Price | $356.41 |
| Median Unit Price | $364.21 |
| Mean Total Price | $1,053.97 |
| Median Total Price | $823.62 |

**TotalPrice Distribution**

| Percentile | Value |
|---|---|
| Min | $11.39 |
| 25th | $410.52 |
| 50th (Median) | $823.62 |
| 75th | $1,578.48 |
| Max | $3,456.40 |

---

## 📦 Product Summary

| Product | Orders | Avg Order Value |
|---|---|---|
| Printer | 181 | $1,080.73 |
| Tablet | 179 | $1,042.28 |
| Chair | 178 | $1,099.00 |
| Laptop | 173 | $1,110.56 |
| Desk | 170 | $985.06 |
| Monitor | 163 | $1,077.62 |
| Phone | 156 | $972.58 |

---

## 📅 Monthly Sales Trends

30 months of data from January 2023 to June 2025. Selected highlights:

| Period | Sales |
|---|---|
| Peak — Jun 2024 | $68,068.54 |
| Peak — May 2023 | $63,836.84 |
| Low — Apr 2023 | $27,751.71 |
| Low — May 2024 | $27,909.11 |

Full month-by-month data is available in the `Monthly_Trends` sheet.

---

## 🚨 Outliers

8 orders were flagged as high-value outliers (all with `Quantity = 5` and `UnitPrice > $670`, resulting in `TotalPrice > $3,350`). These are retained in `Cleaned_Data` but isolated in the `Outliers` sheet for review.

---

## 📊 Data Distributions

**Order Status**

| Status | Count |
|---|---|
| Cancelled | 250 |
| Returned | 247 |
| Pending | 237 |
| Shipped | 235 |
| Delivered | 231 |

**Payment Methods:** Online (258), Cash (246), Credit Card (234), Debit Card (232), Gift Card (230)

**Referral Sources:** Instagram (259), Email (250), Google (241), Facebook (228), Referral (222)

**Coupon Codes:** FREESHIP (313), No Coupon (309), WINTER15 (292), SAVE10 (286)

---

## 🚀 Usage

```python
import pandas as pd

# Load all sheets
xl = pd.read_excel("EDA_Corrected_Dataset.xlsx", sheet_name=None)

df         = xl["Cleaned_Data"]
stats      = xl["Basic_Statistics"]
trends     = xl["Monthly_Trends"]
products   = xl["Product_Summary"]
outliers   = xl["Outliers"]

# Quick preview
print(df.head())
print(trends.plot(x="YearMonth", y="Sales", figsize=(12, 4)))
```

---

## 📌 Notes

- The `YearMonth` column is a derived feature added during EDA for time-series grouping.
- Outliers are flagged but **not removed** from `Cleaned_Data` — use the `Outliers` sheet to filter or exclude them as needed for your analysis.
- This dataset is built on top of `Cleaned_Dataset_DecodeLabs_P1.xlsx` (Phase 1 cleaned data) and carries forward its verified 0% error rate.
