# DAX Measures Reference

All measures below assume the table is named **`Sales Data`** (as loaded from `Sales_Data.xlsx`)
with columns: `Date`, `Region`, `Product`, `Category`, `Quantity`, `Unit Price`, `Total Sales`.

Create each of these under **Modeling → New Measure** in Power BI Desktop.

---

## Core KPIs

```dax
Total Sales = SUM('Sales Data'[Total Sales])
```

```dax
Total Quantity Sold = SUM('Sales Data'[Quantity])
```

```dax
Number of Transactions = COUNTROWS('Sales Data')
```

```dax
Average Order Value = DIVIDE([Total Sales], [Number of Transactions], 0)
```

```dax
Average Unit Price = AVERAGE('Sales Data'[Unit Price])
```

---

## Time Intelligence

> Requires a proper **Date table** marked as a Date Table in Power BI, related to `Sales Data[Date]`.

```dax
Sales MTD =
TOTALMTD([Total Sales], 'Date'[Date])
```

```dax
Sales YTD =
TOTALYTD([Total Sales], 'Date'[Date])
```

```dax
Sales Previous Month =
CALCULATE([Total Sales], DATEADD('Date'[Date], -1, MONTH))
```

```dax
Sales MoM Growth % =
DIVIDE([Total Sales] - [Sales Previous Month], [Sales Previous Month], 0)
```

```dax
Sales Previous Year =
CALCULATE([Total Sales], SAMEPERIODLASTYEAR('Date'[Date]))
```

```dax
Sales YoY Growth % =
DIVIDE([Total Sales] - [Sales Previous Year], [Sales Previous Year], 0)
```

---

## Category & Region Analysis

```dax
% of Total Sales =
DIVIDE([Total Sales], CALCULATE([Total Sales], ALL('Sales Data')), 0)
```

```dax
Top Region Sales =
CALCULATE(
    [Total Sales],
    TOPN(1, VALUES('Sales Data'[Region]), [Total Sales], DESC)
)
```

```dax
Electronics Sales =
CALCULATE([Total Sales], 'Sales Data'[Category] = "Electronics")
```

```dax
Accessories Sales =
CALCULATE([Total Sales], 'Sales Data'[Category] = "Accessories")
```

---

## Ranking

```dax
Product Rank by Sales =
RANKX(ALL('Sales Data'[Product]), [Total Sales], , DESC)
```

```dax
Region Rank by Sales =
RANKX(ALL('Sales Data'[Region]), [Total Sales], , DESC)
```

---

## Conditional Formatting Helper

```dax
Sales Performance Flag =
VAR AvgSales = AVERAGE('Sales Data'[Total Sales])
RETURN
    IF([Total Sales] >= AvgSales, "Above Average", "Below Average")
```

---

## Notes

- `DIVIDE()` is preferred over `/` because it safely returns a fallback value (0 here) instead of `#DIV/0!` errors.
- Time-intelligence measures (`TOTALYTD`, `SAMEPERIODLASTYEAR`, `DATEADD`) require a dedicated **Date** table connected via a relationship to `Sales Data[Date]` — Power BI's auto date/time won't support all of these correctly.
- All measures use implicit filter context — they'll automatically respond to slicers, filters, and visual-level filtering for Region, Category, Product, and Date.
