# 📐 Financial Measures (DAX)

This document defines the core financial KPIs used in the **Financial Overview Dashboard**
built in **Microsoft Fabric / Power BI**.

---

## 💰 Revenue Measures

### Total Revenue
```DAX
Total Revenue =
SUM ( fact_income_statement[revenue] )
```

### Revenue Year-over-Year (YoY) Growth
```DAX
Revenue YoY =
VAR CurrentYearRevenue =
    [Total Revenue]

VAR LastYearRevenue =
    CALCULATE (
        [Total Revenue],
        SAMEPERIODLASTYEAR ( 'calendar'[date] )
    )

RETURN
DIVIDE (
    CurrentYearRevenue - LastYearRevenue,
    LastYearRevenue
)
```

### Revenue (All Years – Ignore Year Filter)
```DAX
Revenue All Years =
CALCULATE (
    [Total Revenue],
    REMOVEFILTERS ( 'calendar'[year] )
)
```

---

## 🧾 Profitability Measures

### Net Income
```DAX
Net Income =
SUM ( fact_income_statement[netIncome] )
```

### Return on Invested Capital (ROIC)
```DAX
ROIC =
VAR NOPAT =
    SUM ( fact_income_statement[operatingIncome] )
    - SUM ( fact_income_statement[incomeTaxExpense] )

VAR InvestedCapital =
    SUM ( fact_balance_sheet[totalAssets] )
    - SUM ( fact_balance_sheet[otherCurrentLiabilities] )

RETURN
DIVIDE ( NOPAT, InvestedCapital )
```

---

## 🏭 Inventory & Efficiency Measures

### Average Inventory
```DAX
Average Inventory =
VAR EndingInventory =
    SUM ( fact_balance_sheet[inventory] )

VAR LastYearInventory =
    CALCULATE (
        SUM ( fact_balance_sheet[inventory] ),
        SAMEPERIODLASTYEAR ( 'calendar'[date] )
    )

RETURN
DIVIDE (
    EndingInventory + LastYearInventory,
    2
)
```

### Inventory Turnover
```DAX
Inventory Turnover =
DIVIDE (
    SUM ( fact_income_statement[costOfRevenue] ),
    [Average Inventory]
)
```

---

## 💵 Cash Flow Measures

### Free Cash Flow (FCF)
```DAX
Free Cash Flow =
SUM ( fact_cash_flow[operatingCashFlow] )
- SUM ( fact_cash_flow[capitalExpenditure] )
```

---

## 📌 Notes
- Annual financial data
- Star schema model
- Shared calendar dimension
- Designed for Fabric semantic model
