# Sales Performance Dashboard (Power BI)

A Power BI dashboard analyzing NordicStyle's 2023–2024 sales, products, customers, and marketing campaigns across
Norway, Sweden, and Denmark. Completed as a final exam project.

![NordicStyle logo](images/nordicstyle_logo.png)

## Files

- [`OUR_FINAL_REPORT.pdf`](OUR_FINAL_REPORT.pdf) — written report with findings, 2025 recommendations, and data-cleaning notes
- [`FINAL_EXAM.pbix`](FINAL_EXAM.pbix) — download and open in
  [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop) (Windows). GitHub can't
  preview `.pbix` files.

## Dashboard pages

- **OverView** — revenue, orders, average order value, and profit, split by country and brand
- **Product Performance** — revenue by brand, category, and product
- **Customer Insights** — customers by city, age, and loyalty tier
- **Marketing Performance** — revenue, orders, and profit by campaign and channel
- **Campaign Details** — products, channels, and yearly results for campaigns
- **Product Tooltip** — monthly revenue trend for a product

## Data model

A star schema: the `Sales-2` fact table, dimensions for customers, products, dates, campaigns, and channels, plus a
`WebsiteTraffic` table.

Main cleaning steps:

- Combined percentage and amount discounts into one numeric column
- Standardized channel names, date formats, and decimal separators
- Removed duplicate IDs and rows missing a price or customer
- Corrected country codes using the customer's city
- Set missing unit costs to 0, which slightly overstates gross profit

## Key figures, 2023–2024

| Metric | Value |
| --- | --- |
| Total revenue | about NOK 108.9M |
| Gross profit | about NOK 51.5M (47% margin) |
| Orders | about 65.4K |
| Average order value | about NOK 1.7K |
| Revenue growth, 2023 to 2024 | about 27% |

Total revenue is quantity × unit price, before discounts and returns.

## Tools

Power BI · Power Query · DAX
