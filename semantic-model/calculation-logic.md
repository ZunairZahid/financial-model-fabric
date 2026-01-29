# Calculation Logic & Business Assumptions

## 1. Overview
This document explains the financial logic, assumptions, and methodology used to calculate KPIs
in the Financial Overview dashboard built using Microsoft Fabric and Power BI Semantic Model.

The objective is to ensure transparency, auditability, and consistency of financial calculations.

---

## 2. Data Granularity Assumptions
- All financial data is **annual**
- Each record represents **full fiscal-year aggregated values**
- No monthly or quarterly granularity is available
- Time intelligence calculations operate at **year-end level**

This design supports high-level financial performance analysis rather than trend analysis within a year.

---

## 3. Calendar & Time Intelligence Logic
- A dedicated `calendar` dimension is used
- Fiscal years align with calendar years
- `SAMEPERIODLASTYEAR()` compares **full-year values only**
- No partial-period or YTD logic is applied

---

## 4. Revenue Logic
**Source:** Income Statement  
**Column:** `revenue`

- Revenue values are already aggregated at yearly level
- `SUM()` is used to maintain semantic consistency across visuals
- Enables filtering by company and year without breaking calculations

---

## 5. Profitability Metrics

### Net Income
**Definition:** Profit after all expenses and taxes  
**Source:** Income Statement → `netIncome`

Used as a core profitability indicator.

---

### ROIC (Return on Invested Capital)

**Formula:**
ROIC = NOPAT / Invested Capital

**Where:**
- NOPAT = Operating Income − Income Tax Expense
- Invested Capital = Total Assets − Other Current Liabilities

**Assumptions:**
- Excess cash is not separately identified
- Other current liabilities are treated as non-interest-bearing
- Calculation is aligned with standard corporate finance practice

ROIC is used to evaluate how efficiently capital is deployed to generate operating profits.

---

## 6. Cash Flow Metrics

### Free Cash Flow

**Formula:**
Free Cash Flow = Operating Cash Flow − Capital Expenditure

**Rationale:**
- Indicates cash available to equity and debt holders
- Commonly used in valuation and financial health analysis

---

## 7. Efficiency Metrics

### Inventory Turnover

**Formula:**
Inventory Turnover = Cost of Revenue / Average Inventory

**Average Inventory Calculation:**
(Ending Inventory + Prior Year Inventory) / 2

**Assumptions:**
- Inventory values represent year-end balances
- Prior year inventory is used as a proxy due to lack of intra-year data

---

## 8. Year-over-Year (YoY) Growth Logic

**Formula:**
(Current Year − Prior Year) / Prior Year

**Notes:**
- YoY is calculated using full fiscal-year values
- Not suitable for monthly or quarterly trend analysis
- Requires a properly configured calendar dimension

---

## 9. Modeling Decisions

- KPIs are calculated in the **Power BI Semantic Model**
- Enables reuse across reports
- Avoids duplication of logic in Gold layer
- Supports future use of Calculation Groups

---

## 10. Limitations
- No quarterly or monthly trend analysis
- Average inventory is approximated
- ROIC may differ from audited financial statements due to data constraints

---

## 11. Intended Use
This model is intended for:
- High-level financial performance review
- Executive dashboards
- Analytical case studies and portfolio demonstrations
