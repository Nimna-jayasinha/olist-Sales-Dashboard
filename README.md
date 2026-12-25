# Olist E-Commerce Sales Dashboard

An interactive Power BI dashboard that analyses 98,000+ orders from Olist, a Brazilian online marketplace. The data comes from SQL Server and is modelled as a star schema with DAX measures.

![Executive Summary page](screenshots/01-executive-summary.png)

## Questions it answers

- How are sales, orders and freight costs changing over time?
- Which states, product categories and sellers bring in the most sales?
- How do customers pay?
- What share of orders is delivered?

## Key findings

| Measure | Result |
|---|---|
| Total sales (product price, excluding freight) | R$13.59M |
| Total orders | 98,666 |
| Average order value | R$137.75 |
| Total freight | R$2.25M |
| Total paid by customers | R$16.01M |

- **Sales peaked in November 2017** at about R$1.01M, then stayed at roughly R$0.84M to R$1.0M a month in 2018.
- **São Paulo (SP) is the biggest market**, with about 38% of total sales, followed by Rio de Janeiro (RJ) and Minas Gerais (MG).
- **Health and beauty is the top category**, ahead of watches and gifts, and bed, bath and table.
- **Credit cards make up 78% of payment value.** Boleto, a Brazilian payment slip, is second with 18%.

## Dashboard pages

### 1. Executive Summary

Main figures, top categories, states and sellers, payment types, order status, and a map of orders by state. Shown at the top of this page.

### 2. Trend Analysis

Monthly sales, orders and freight, monthly growth, sales by quarter, and trends for the top categories. Includes a year filter.

![Trend Analysis page](screenshots/02-trend-analysis.png)

### 3. Interactive Analysis

Filters for year, state, category, order status and seller, with a city table and a breakdown tree for exploring sales.

![Interactive Analysis page](screenshots/03-interactive-analysis.png)

## Data model

A star schema with one fact table and six dimension tables:

| Table | Contents |
|---|---|
| `FactSales` | Order items: price, freight, order status and purchase date |
| `DimCustomer` | Customer city and state |
| `DimProduct` | Product category (Portuguese and English), size and weight |
| `DimSeller` | Seller city and state |
| `DimDate` | Date, month, quarter and year |
| `DimPayment` | Payment type, instalments and value |
| `DimLocation` | Postcode coordinates, city and state |

### Main DAX measures

```dax
Total Sales = SUM(FactSales[price])

Total Orders = DISTINCTCOUNT(FactSales[order_id])

AOV = DIVIDE([Total Sales], [Total Orders])

Total Paid = SUM(DimPayment[payment_value])

Monthly Sales Growth % =
VAR PrevMonthSales = CALCULATE([Total Sales], DATEADD('DimDate'[Date], -1, MONTH))
RETURN
    DIVIDE([Total Sales] - PrevMonthSales, PrevMonthSales, 0)
```

## Tools

- Power BI Desktop
- DAX
- SQL Server

## How to open it

1. Install [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop) (free, Windows only).
2. Download `olist-sales-dashboard.pbix` from this repository.
3. Open the file. The data is saved inside it, so no database is needed.

**Refresh** will not work on other computers, because it needs the original local SQL Server database.

## Notes on the data

- September 2018 has only one order, so it is left out of the trend charts. It still counts in the overall totals.
- Q3 2018 covers July and August only.
- The trend charts show 2017 and 2018. The few orders from late 2016 count only in the overall totals.
- Total paid is higher than total sales because payments include freight.
- Sellers are shown by shortened ID, because the dataset does not include their names.

## Team

| Member | Student ID | Responsibility |
|---|---|---|
| Jayasinha W.M.S.S.N | IT24104076 | Executive Summary page, final checks and corrections |
| Gamlath G.M.W.S | IT24102959 | SQL Server database, data import and cleaning |
| Udayanga G.W.A | IT24103260 | Star schema data model and DAX measures |
| Fernando W.N.M.D | IT24102688 | Trend Analysis and Interactive Analysis pages |

## Data source

[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) on Kaggle, shared under the CC BY-NC-SA 4.0 license. The data belongs to Olist and is used here for learning, not commercial use.

## Project structure

```text
olist-sales-dashboard/
├── olist-sales-dashboard.pbix
├── README.md
└── screenshots/
    ├── 01-executive-summary.png
    ├── 02-trend-analysis.png
    └── 03-interactive-analysis.png
```
