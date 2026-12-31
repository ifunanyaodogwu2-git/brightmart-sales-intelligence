# Example Power BI measures

These examples use the original CSV column names with a table named Sales. They are reconstructed examples, not extracted from the original PBIX.

```dax
Total Orders = DISTINCTCOUNT('Sales'[Transaction_ID])

Total Sales = SUM('Sales'[Sales_Amount])

Total Units Sold = SUM('Sales'[Quantity])

Average Order Value = DIVIDE([Total Sales], [Total Orders], 0)
```

Format Total Sales and Average Order Value using the currency confirmed in the data source (NGN in the case study). The full supplied CSV should produce 1,000 orders, 854,121.33 total sales, 4,018 units and 854.12 average order value.

Filter the date axis to January–June 2026 when reporting the supplied dataset. Do not interpret dates outside the dataset as zero revenue. These measures are intended for an authorized transaction-level source, not the pre-aggregated public CSVs.
