# Sales Dashboard

A Power BI sales analytics dashboard built on 2024 transactional sales data.

## 📁 Project Structure

```
Sales-Dashboard/
│
├── Sales_Dashboard.pbix     # Power BI report file (build in Power BI Desktop)
├── Sales_Data.xlsx          # Source data + summary calculations
├── Dashboard.png            # Dashboard preview screenshot
├── README.md                # This file
└── DAX_Measures.md          # Reference sheet for all DAX measures used
```

## 📊 Data Overview

**File:** `Sales_Data.xlsx`

| Sheet | Contents |
|---|---|
| `Sales Data` | 250 raw sales transactions — Date, Region, Product, Category, Quantity, Unit Price, Total Sales (formula-driven) |
| `Summary` | Auto-calculated KPIs and Region/Category breakdowns using `SUMIFS` |

### Data Dictionary

| Column | Type | Description |
|---|---|---|
| `Date` | Date | Transaction date (2024) |
| `Region` | Text | North / South / East / West |
| `Product` | Text | Laptop, Mobile, Tablet, Headphones, Smartwatch, Monitor |
| `Category` | Text | Electronics / Accessories |
| `Quantity` | Number | Units sold in the transaction |
| `Unit Price` | Currency | Price per unit (₹) |
| `Total Sales` | Currency (formula) | `Quantity × Unit Price` |

## 🚀 How to Build the Dashboard

1. Open **Power BI Desktop**
2. **Get Data → Excel** → select `Sales_Data.xlsx` → load the `Sales Data` sheet
3. Go to **Modeling → New Measure** and add the measures listed in [`DAX_Measures.md`](./DAX_Measures.md)
4. Build visuals:
   - **Card visuals** for Total Sales, Total Quantity, Avg Order Value
   - **Bar chart** — Sales by Region
   - **Pie/Donut chart** — Sales by Category
   - **Line chart** — Sales trend over time (by month)
   - **Table/Matrix** — Product-level breakdown
5. Save as `Sales_Dashboard.pbix`
6. Export a screenshot of the finished dashboard as `Dashboard.png`

## 📈 Key Metrics Tracked

- Total Sales (₹)
- Total Quantity Sold
- Average Order Value
- Number of Transactions
- Sales by Region
- Sales by Category
- Monthly Sales Trend

## 🛠 Tools Used

- **Power BI Desktop** — dashboard/report building
- **Excel** — source data + pre-aggregated summary tables
- **DAX** — calculated measures (see `DAX_Measures.md`)

## 📝 Notes

- `Sales_Data.xlsx` uses live formulas (`SUMIFS`, `SUM`, `COUNTA`) — the Summary sheet recalculates automatically if raw data changes.
- The `.pbix` file must be created/opened in **Power BI Desktop** (Windows) — it cannot be generated from a script since it's a proprietary binary format.
