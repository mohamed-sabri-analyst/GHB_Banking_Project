# GHB Banking & Compliance Analytics – DAX Library

Star schema model. `DimDate` is marked as the date table. Measures are grouped in a `_Measures` table, one display folder per section.

## 0) Relationships

| From (Many) | To (One) | Note |
|---|---|---|
| FactTransactions[TransactionDate] | DimDate[Date] | Active |
| FactTransactions[CustomerID] / [BranchID] / [ProductID] / [MCC] / [CounterpartyCountry] | DimCustomer / DimBranch / DimProduct / DimMerchantCategory / DimCountry[Country] | |
| FactComplianceAlerts[AlertDate] | DimDate[Date] | Active |
| FactComplianceAlerts[ClosedDate] | DimDate[Date] | **Inactive** (used with USERELATIONSHIP) |
| FactComplianceAlerts[CustomerID] | DimCustomer[CustomerID] | |
| FactLoanSnapshot[SnapshotDate] | DimDate[Date] | |
| FactLoanSnapshot[LoanID] | DimLoan[LoanID] | |
| DimLoan[CustomerID] / [BranchID] / [ProductID] | DimCustomer / DimBranch / DimProduct | |
| FactInvestmentTrades[TradeDate] | DimDate[Date] | |
| FactInvestmentTrades[CustomerID] / [InstrumentID] | DimCustomer / DimInstrument | |
| FactInstrumentPrices[PriceDate] | DimDate[Date] | |
| FactInstrumentPrices[InstrumentID] | DimInstrument[InstrumentID] | |
| FactBranchPnL[MonthEndDate] | DimDate[Date] | |
| FactBranchPnL[BranchID] | DimBranch[BranchID] | |
| DimCustomer[PrimaryBranchID] | DimBranch[BranchID] | Inactive (optional) |

> Power Query types: date columns as Date and ID columns as Text. `ClosedDate` (Date) and `ResolutionDays` (Whole number) are blank for open alerts.

---

## 1) Retail & Card Operations  (Display folder: `1 Retail Ops`)

```dax
Completed Txn Count =
CALCULATE ( COUNTROWS ( FactTransactions ), FactTransactions[Status] = "Completed" )

Credit Volume QAR =
CALCULATE ( SUM ( FactTransactions[AmountQAR] ),
    FactTransactions[Status] = "Completed", FactTransactions[Direction] = "Credit" )

Debit Volume QAR =
CALCULATE ( SUM ( FactTransactions[AmountQAR] ),
    FactTransactions[Status] = "Completed", FactTransactions[Direction] = "Debit" )

Net Flow QAR = [Credit Volume QAR] - [Debit Volume QAR]

Card Spend QAR =
CALCULATE ( SUM ( FactTransactions[AmountQAR] ),
    FactTransactions[TransactionType] = "Card Purchase", FactTransactions[Status] = "Completed" )

Card Txn Count =
CALCULATE ( COUNTROWS ( FactTransactions ),
    FactTransactions[TransactionType] = "Card Purchase", FactTransactions[Status] = "Completed" )

Avg Card Ticket QAR = DIVIDE ( [Card Spend QAR], [Card Txn Count] )

Txn Fee Income QAR =
CALCULATE ( SUM ( FactTransactions[FeeQAR] ), FactTransactions[Status] = "Completed" )

Failure Rate % =
DIVIDE ( CALCULATE ( COUNTROWS ( FactTransactions ), FactTransactions[Status] = "Failed" ),
         COUNTROWS ( FactTransactions ) )

Digital Txn Share % =
DIVIDE (
    CALCULATE ( [Completed Txn Count],
        FactTransactions[Channel] IN { "Mobile App", "Online Banking", "E-Commerce" } ),
    [Completed Txn Count] )

Active Customers =
CALCULATE ( DISTINCTCOUNT ( FactTransactions[CustomerID] ), FactTransactions[Status] = "Completed" )

Spend per Active Customer = DIVIDE ( [Card Spend QAR], [Active Customers] )

-- Time intelligence
Card Spend YTD = TOTALYTD ( [Card Spend QAR], DimDate[Date] )
Card Spend PY  = CALCULATE ( [Card Spend QAR], SAMEPERIODLASTYEAR ( DimDate[Date] ) )
Card Spend YoY % = DIVIDE ( [Card Spend QAR] - [Card Spend PY], [Card Spend PY] )
Card Spend PM  = CALCULATE ( [Card Spend QAR], DATEADD ( DimDate[Date], -1, MONTH ) )
Card Spend MoM % = DIVIDE ( [Card Spend QAR] - [Card Spend PM], [Card Spend PM] )
Card Spend Rolling 3M =
CALCULATE ( [Card Spend QAR], DATESINPERIOD ( DimDate[Date], MAX ( DimDate[Date] ), -3, MONTH ) )

-- Conditional-format helper (Format > Field value)
YoY Color =
SWITCH ( TRUE (), [Card Spend YoY %] >= 0.1, "#2E8B57", [Card Spend YoY %] >= 0, "#C9A227", "#C0392B" )
```

## 2) Compliance & AML  (Display folder: `2 Compliance`)

```dax
Alerts = COUNTROWS ( FactComplianceAlerts )

Open Alerts = CALCULATE ( [Alerts], FactComplianceAlerts[IsClosed] = 0 )
Closed Alerts = CALCULATE ( [Alerts], FactComplianceAlerts[IsClosed] = 1 )

Critical Open Alerts =
CALCULATE ( [Alerts], FactComplianceAlerts[IsClosed] = 0, FactComplianceAlerts[Severity] = "Critical" )

-- Alerts closed in the period (inactive ClosedDate relationship)
Alerts Closed in Period =
CALCULATE ( COUNTROWS ( FactComplianceAlerts ),
    USERELATIONSHIP ( FactComplianceAlerts[ClosedDate], DimDate[Date] ) )

False Positive Rate % =
DIVIDE ( CALCULATE ( [Alerts], FactComplianceAlerts[Status] = "Closed - False Positive" ), [Closed Alerts] )

STR Filed = CALCULATE ( [Alerts], FactComplianceAlerts[STRFiled] = 1 )
STR Conversion % = DIVIDE ( [STR Filed], [Closed Alerts] )

SLA Breaches = CALCULATE ( [Alerts], FactComplianceAlerts[SLABreached] = 1 )
SLA Compliance % = 1 - DIVIDE ( [SLA Breaches], [Alerts] )

Avg Resolution Days = AVERAGE ( FactComplianceAlerts[ResolutionDays] )

Avg Open Alert Age (Days) =
VAR AsOf = CALCULATE ( MAX ( DimDate[Date] ), REMOVEFILTERS ( DimDate ) )
RETURN
AVERAGEX (
    FILTER ( FactComplianceAlerts, FactComplianceAlerts[IsClosed] = 0 ),
    DATEDIFF ( FactComplianceAlerts[AlertDate], AsOf, DAY ) )

Weighted Risk Score =
SUMX ( FactComplianceAlerts,
    SWITCH ( FactComplianceAlerts[Severity], "Critical", 10, "High", 5, "Medium", 2, 1 ) )

Flagged Txn Rate % =
DIVIDE ( CALCULATE ( COUNTROWS ( FactTransactions ), FactTransactions[IsFlagged] = 1 ),
         COUNTROWS ( FactTransactions ) )

Flagged Volume QAR =
CALCULATE ( SUM ( FactTransactions[AmountQAR] ), FactTransactions[IsFlagged] = 1 )

-- Customer risk / KYC (use with DimCustomer)
Customers = DISTINCTCOUNT ( DimCustomer[CustomerID] )
High Risk Customers % =
DIVIDE ( CALCULATE ( [Customers], DimCustomer[RiskRating] = "High" ), [Customers] )
PEP Customers = CALCULATE ( [Customers], DimCustomer[IsPEP] = "Yes" )
KYC Compliance % =
DIVIDE ( CALCULATE ( [Customers], DimCustomer[KYCStatus] = "Verified" ), [Customers] )
```

## 3) Lending & Credit Risk (IFRS 9)  (Display folder: `3 Credit Risk`)

```dax
-- Semi-additive: latest snapshot in context
Gross Loans QAR =
VAR LastSnap = MAX ( FactLoanSnapshot[SnapshotDate] )
RETURN CALCULATE ( SUM ( FactLoanSnapshot[OutstandingQAR] ), FactLoanSnapshot[SnapshotDate] = LastSnap )

NPL Balance QAR =
VAR LastSnap = MAX ( FactLoanSnapshot[SnapshotDate] )
RETURN CALCULATE ( SUM ( FactLoanSnapshot[OutstandingQAR] ),
    FactLoanSnapshot[SnapshotDate] = LastSnap, FactLoanSnapshot[DaysPastDue] >= 90 )

Stage 2 Balance QAR =
VAR LastSnap = MAX ( FactLoanSnapshot[SnapshotDate] )
RETURN CALCULATE ( SUM ( FactLoanSnapshot[OutstandingQAR] ),
    FactLoanSnapshot[SnapshotDate] = LastSnap, FactLoanSnapshot[IFRS9Stage] = 2 )

NPL Ratio % = DIVIDE ( [NPL Balance QAR], [Gross Loans QAR] )
Stage 2 Ratio % = DIVIDE ( [Stage 2 Balance QAR], [Gross Loans QAR] )

Total Provisions QAR =
VAR LastSnap = MAX ( FactLoanSnapshot[SnapshotDate] )
RETURN CALCULATE ( SUM ( FactLoanSnapshot[ProvisionQAR] ), FactLoanSnapshot[SnapshotDate] = LastSnap )

Coverage Ratio % = DIVIDE ( [Total Provisions QAR], [NPL Balance QAR] )

Provisions PM QAR = CALCULATE ( [Total Provisions QAR], DATEADD ( DimDate[Date], -1, MONTH ) )
Provision Charge QAR = [Total Provisions QAR] - [Provisions PM QAR]

Avg Gross Loans QAR =
AVERAGEX ( VALUES ( FactLoanSnapshot[SnapshotDate] ),
    CALCULATE ( SUM ( FactLoanSnapshot[OutstandingQAR] ) ) )

Profit Income QAR = SUM ( FactLoanSnapshot[ProfitIncomeQAR] )

Annualised Portfolio Yield % =
DIVIDE (
    [Profit Income QAR] * 12 / DISTINCTCOUNT ( FactLoanSnapshot[SnapshotDate] ),
    [Avg Gross Loans QAR] )

-- New NPL inflow (monthly): loans past 90 days this month that were not the month before
New NPL Inflow QAR =
VAR CurSnap  = MAX ( FactLoanSnapshot[SnapshotDate] )
VAR PrevSnap = EOMONTH ( CurSnap, -1 )
RETURN
SUMX (
    FILTER (
        VALUES ( FactLoanSnapshot[LoanID] ),
        CALCULATE ( MAX ( FactLoanSnapshot[DaysPastDue] ), REMOVEFILTERS ( DimDate ),
                    FactLoanSnapshot[SnapshotDate] = CurSnap ) >= 90
        &&
        CALCULATE ( MAX ( FactLoanSnapshot[DaysPastDue] ), REMOVEFILTERS ( DimDate ),
                    FactLoanSnapshot[SnapshotDate] = PrevSnap ) < 90
    ),
    CALCULATE ( SUM ( FactLoanSnapshot[OutstandingQAR] ), REMOVEFILTERS ( DimDate ),
                FactLoanSnapshot[SnapshotDate] = CurSnap ) )

Loans Count = DISTINCTCOUNT ( FactLoanSnapshot[LoanID] )
```

## 4) Investments & Wealth  (Display folder: `4 Investments`)

```dax
Net Invested QAR = SUM ( FactInvestmentTrades[SignedAmountQAR] )   -- Buy positive / Sell negative
Trade Fee Income QAR = SUM ( FactInvestmentTrades[FeeQAR] )
Investors = DISTINCTCOUNT ( FactInvestmentTrades[CustomerID] )

Units Held =
VAR AsOf = MAX ( DimDate[Date] )
RETURN CALCULATE ( SUM ( FactInvestmentTrades[SignedUnits] ),
    REMOVEFILTERS ( DimDate ), DimDate[Date] <= AsOf )

Latest NAV QAR =
LASTNONBLANKVALUE ( DimDate[Date], CALCULATE ( SUM ( FactInstrumentPrices[NAVPerUnitQAR] ) ) )

AUM QAR =
SUMX ( VALUES ( DimInstrument[InstrumentID] ), [Units Held] * [Latest NAV QAR] )

AUM PM QAR = CALCULATE ( [AUM QAR], DATEADD ( DimDate[Date], -1, MONTH ) )

-- Monthly market return, excluding flows
Market Return MoM % =
DIVIDE ( [AUM QAR] - [AUM PM QAR] - [Net Invested QAR], [AUM PM QAR] )

Shariah Share of AUM % =
DIVIDE ( CALCULATE ( [AUM QAR], DimInstrument[ShariahType] = "Islamic" ), CALCULATE ( [AUM QAR], REMOVEFILTERS ( DimInstrument ) ) )
```

## 5) Branch Performance & Profitability  (Display folder: `5 Branch P&L`)

```dax
Total Revenue QAR =
SUM ( FactBranchPnL[NetProfitIncomeQAR] ) + SUM ( FactBranchPnL[FeeIncomeQAR] ) + SUM ( FactBranchPnL[CardInterchangeQAR] )

Revenue Target QAR = SUM ( FactBranchPnL[RevenueTargetQAR] )
Revenue vs Target % = DIVIDE ( [Total Revenue QAR], [Revenue Target QAR] )
Revenue Variance QAR = [Total Revenue QAR] - [Revenue Target QAR]

Operating Expense QAR = SUM ( FactBranchPnL[OperatingExpenseQAR] )
Cost-to-Income % = DIVIDE ( [Operating Expense QAR], [Total Revenue QAR] )
Net Operating Profit QAR = [Total Revenue QAR] - [Operating Expense QAR] - SUM ( FactBranchPnL[CreditCostQAR] )
Net Margin % = DIVIDE ( [Net Operating Profit QAR], [Total Revenue QAR] )

Complaints SLA % = DIVIDE ( SUM ( FactBranchPnL[ComplaintsWithinSLA] ), SUM ( FactBranchPnL[ComplaintsReceived] ) )
Avg CSAT = AVERAGE ( FactBranchPnL[CSATScore] )
New Accounts = SUM ( FactBranchPnL[NewAccountsOpened] )
Revenue per Branch = DIVIDE ( [Total Revenue QAR], DISTINCTCOUNT ( FactBranchPnL[BranchID] ) )

Revenue YTD = TOTALYTD ( [Total Revenue QAR], DimDate[Date] )
Revenue PY  = CALCULATE ( [Total Revenue QAR], SAMEPERIODLASTYEAR ( DimDate[Date] ) )
Revenue YoY % = DIVIDE ( [Total Revenue QAR] - [Revenue PY], [Revenue PY] )

-- Dynamic page title
Page Title =
"Executive Overview – " & SELECTEDVALUE ( DimDate[Year], "2023–2025" )
```


