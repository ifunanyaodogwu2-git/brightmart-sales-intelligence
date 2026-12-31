# BrightMart Sales Intelligence

**Ifunanya Odogwu | Business Analyst | Power BI · Retail Analytics**

An interactive retail analytics case study consolidating transaction, product, store and payment information into a single view of sales performance.

[View Power BI dashboard](https://app.powerbi.com/view?r=eyJrIjoiYTE2N2NkYTMtYjgzZS00ODEyLTgyMmMtYTM5MDFmNzc2Y2MzIiwidCI6ImI3ZmE1MTQ0LTY0YzUtNDllZS1hMmU1LTBjYmYzNmQ2OTQ3OCIsImMiOjh9) · [Professional portfolio](https://ifunanyaodogwu.vercel.app/) · [Dashboard case study](case_study.pdf)

## Dashboard preview

![BrightMart sales dashboard](dashboard.png)

## Business objectives

- Consolidate retail performance reporting across four stores.
- Compare sales, orders, units sold and average order value.
- Identify revenue concentration by product and category, monitor monthly sales and evaluate payment mix.

## Verified KPIs

| Metric | Result |
|---|---:|
| Unique orders | 1,000 |
| Total sales (NGN, as labelled in the case study) | 854,121.33 |
| Units sold | 4,018 |
| Average order value (NGN) | 854.12 |
| Stores | 4 |
| Coverage | January–June 2026 |

## Key insights

- **Store performance:** Abuja led with 238,042.14 in sales (27.87% of the total), followed by Lagos (228,034.43), Port Harcourt (205,905.61) and Ibadan (182,139.15).
- **Product concentration:** Electronics contributed 555,787.56 (65.07% of revenue); Furniture contributed 224,302.33 and Accessories 74,031.44. Laptops alone accounted for 47.45% of revenue.
- **Monthly performance:** January led at 159,093.15. April was the lowest observed month at 111,043.91, followed by recovery to 156,077.51 in June (40.55% above April).
- **Payment mix:** Card payments led at 224,917.82, followed by cash (217,676.13), POS (216,036.08) and bank transfer (195,491.30).

## Methodology and tools

- Validate transaction identifiers, dates and missing values.
- Reconcile recorded sales against quantity × unit price × (1 − discount), rounded to two decimal places.
- Aggregate revenue, unique order counts and quantity by store, product, category, month and payment method.
- Use existing Power BI visuals and filters by salesperson, category, store and date to support exploratory reporting.

## Recommendations

- Investigate the April downturn and factors contributing to June's recovery.
- Assess product concentration risk and explore cross-selling complementary products.
- Compare store performance against local demand, costs and targets before judging underperformance.
- Monitor payment preferences; evaluate reliability and costs separately.

## Repository contents

- [Dashboard screenshot](dashboard.png)
- [Dashboard case study PDF](case_study.pdf)
- [Sales by store](sales_by_store.csv)
- [Sales by category](sales_by_category.csv)
- [Sales by product](sales_by_product.csv)
- [Monthly sales](sales_by_month.csv)
- [Sales by payment method](sales_by_payment_method.csv)
- [Example DAX measures](DAX_Measures.md)

## Data validation and limitations

The supplied CSV has 1,000 unique transaction IDs, no missing values and transaction-level sales amounts that reconcile to the stated price and discount formula. The exact sales total is 854,121.33; the existing dashboard displays a rounded 854.12K. Currency is interpreted as NGN from the existing case study; the CSV itself has no currency field.

The source CSV covers only January 1 to June 30, 2026. The pre-existing screenshot and presentation may display July–December on the monthly chart; those months are not supported by the supplied CSV and should not be treated as zero sales, a Q3/Q4 slump or an annual trend. The later Sales Diagnostic presentation is excluded because it makes annual and category-concentration claims contradicted by the CSV. This README and aggregate tables are the verified analysis. 

The original PBIX was not provided, so no original DAX or refresh schedule was verified. The DAX examples are reconstructed. Seller names and individual transaction records are excluded from this public package. Recommendations are not measured business outcomes; no cost, profit, inventory or payment failure data was supplied.
