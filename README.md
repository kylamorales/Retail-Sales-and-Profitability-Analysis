# Retail Sales and Profitability Analysis

An Excel portfolio project analyzing Superstore sales, profit, and discounts from 2014 to 2017.

## Project objective

Explore which product categories and sub-categories drive sales and profit, and investigate where discounts are associated with losses.

## Dashboard

![Retail Sales Dashboard](Retail_Sales_Dashboard.png)

## Dataset

Source: [Superstore Dataset on Kaggle](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final).

The dataset contains 9,994 product-level rows across 5,009 distinct orders. Each row represents a product line within an order. Order IDs can therefore repeat.

## Tools and methods

- Microsoft Excel
- PivotTables to summarize sales, profit, and discounts
- Excel formulas for total sales, total profit, distinct orders, and profit margin
- Charts and a dashboard to communicate findings

Profit margin is calculated as total profit divided by total sales. Orders are counted using distinct Order IDs.

## Key results

| Metric | Result |
|---|---:|
| Total sales | $2,297,200.86 |
| Total profit | $286,397.02 |
| Total orders | 5,009 |
| Profit margin | 12.47% |

## Key findings

- Technology had the highest category sales at $836,154.03.
- Copiers had the highest sub-category profit at $55,617.82.
- Tables recorded the largest sub-category loss at $17,725.48.
- Tables at a 50% discount had a profit margin of -63.00%, compared with 18.55% at 0% discount.

## Recommendation

Review discount policies for Tables, particularly at 40%–50%. Test lower discounts and monitor sales volume and profit margin.

The historical data shows an association between discount levels and profitability. Product mix and other factors may also explain the differences.

## Project files

- `Retail_Sales_Analysis.xlsx` — Excel workbook with the data, PivotTables, calculations, and dashboard.
- `Retail_Sales_Dashboard.png` — Dashboard preview.
- `README.md` — Project overview and findings.
