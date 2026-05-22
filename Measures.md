# DAX Measures Reference

All 65 measures in the **Loan Disbursement & Risk Dashboard** semantic model, stored in
the dedicated `_Measures` table and organised into 8 display-folder layers.

---

## Layer 1 — Volume

Base aggregations — the foundation every other layer builds on.

```dax
Total Loans Disbursed =
COUNTROWS ( FactLoanDisbursements )

Total Disbursed Amount =
SUM ( FactLoanDisbursements[LoanAmount] )

Total EMI Collected =
SUM ( FactRepayments[AmountPaid] )

Total EMI Scheduled =
SUM ( FactRepayments[ScheduledEMI] )

Active Customers =
DISTINCTCOUNT ( FactLoanDisbursements[CustomerKey] )

Avg Interest Rate =
AVERAGE ( FactLoanDisbursements[InterestRate] )

Repayment Count =
COUNTROWS ( FactRepayments )
```

---

## Layer 2 — Risk & Quality

Credit-risk and collections KPIs.

```dax
Defaulted Loans =
CALCULATE (
    [Total Loans Disbursed],
    FactLoanDisbursements[LoanStatus] = "Defaulted"
)

Default Rate % =
DIVIDE ( [Defaulted Loans], [Total Loans Disbursed] )

NPA Amount =
CALCULATE (
    SUM ( FactRepayments[ScheduledEMI] ),
    FactRepayments[DaysPastDue] > 90
)

NPA Ratio % =
DIVIDE ( [NPA Amount], [Total EMI Scheduled] )

Collection Efficiency % =
DIVIDE ( [Total EMI Collected], [Total EMI Scheduled] )

On-Time Payment Rate % =
VAR OnTime =
    CALCULATE (
        COUNTROWS ( FactRepayments ),
        FactRepayments[PaymentStatus] = "Paid On-Time"
    )
VAR Settled =
    CALCULATE (
        COUNTROWS ( FactRepayments ),
        FactRepayments[PaymentStatus] IN { "Paid On-Time", "Paid Late" }
    )
RETURN
    DIVIDE ( OnTime, Settled )

Weighted Avg Interest Rate =
DIVIDE (
    SUMX (
        FactLoanDisbursements,
        FactLoanDisbursements[LoanAmount] * FactLoanDisbursements[InterestRate]
    ),
    [Total Disbursed Amount]
)

% of Repayments =
DIVIDE (
    COUNTROWS ( FactRepayments ),
    CALCULATE ( COUNTROWS ( FactRepayments ), ALLSELECTED ( FactRepayments ) )
)
```

---

## Layer 3 — Time Intelligence

Period-over-period analysis. Relies on `DimDate` being marked as the date table.

```dax
Disbursed Amount LY =
CALCULATE (
    [Total Disbursed Amount],
    SAMEPERIODLASTYEAR ( DimDate[Date] )
)

Disbursement YoY % =
VAR Curr = [Total Disbursed Amount]
VAR Prior = [Disbursed Amount LY]
RETURN
    DIVIDE ( Curr - Prior, Prior )

Disbursed Amount YTD =
TOTALYTD (
    [Total Disbursed Amount],
    DimDate[Date],
    "31/03"            -- Indian fiscal year end
)

Disbursed Amount MoM % =
VAR Curr = [Total Disbursed Amount]
VAR Prior =
    CALCULATE ( [Total Disbursed Amount], DATEADD ( DimDate[Date], -1, MONTH ) )
RETURN
    DIVIDE ( Curr - Prior, Prior )

Rolling 3M Disbursement =
CALCULATE (
    [Total Disbursed Amount],
    DATESINPERIOD ( DimDate[Date], MAX ( DimDate[Date] ), -3, MONTH )
)
```

---

## Layer 4 — Advanced Patterns

Role-playing dimensions, ranking, ratio-to-parent, and dynamic text.

```dax
-- Activates the INACTIVE DimDate -> PaymentDateKey relationship
Collections by Payment Date =
CALCULATE (
    [Total EMI Collected],
    USERELATIONSHIP ( DimDate[DateKey], FactRepayments[PaymentDateKey] )
)

-- Collection efficiency computed on the payment-date role-playing relationship
Collection Efficiency % (Payment Date) =
VAR Collected =
    CALCULATE (
        [Total EMI Collected],
        USERELATIONSHIP ( DimDate[DateKey], FactRepayments[PaymentDateKey] )
    )
VAR Scheduled =
    CALCULATE (
        [Total EMI Scheduled],
        USERELATIONSHIP ( DimDate[DateKey], FactRepayments[PaymentDateKey] )
    )
RETURN
    DIVIDE ( Collected, Scheduled )

Branch Default Rank =
IF (
    HASONEVALUE ( DimBranch[BranchName] ),
    RANKX ( ALL ( DimBranch[BranchName] ), [Default Rate %], , DESC )
)

Branch Disbursement Rank =
IF (
    HASONEVALUE ( DimBranch[BranchName] ),
    RANKX ( ALL ( DimBranch[BranchName] ), [Total Disbursed Amount], , DESC )
)

Officer Default Rank =
IF (
    HASONEVALUE ( DimLoanOfficer[OfficerName] ),
    RANKX ( ALL ( DimLoanOfficer[OfficerName] ), [Default Rate %], , DESC )
)

Officer Disbursement Rank =
IF (
    HASONEVALUE ( DimLoanOfficer[OfficerName] ),
    RANKX ( ALL ( DimLoanOfficer[OfficerName] ), [Total Disbursed Amount], , DESC )
)

% of Total Disbursement =
DIVIDE (
    [Total Disbursed Amount],
    CALCULATE ( [Total Disbursed Amount], ALLSELECTED ( FactLoanDisbursements ) )
)

Customers at Risk =
CALCULATE (
    DISTINCTCOUNT ( FactRepayments[CustomerKey] ),
    FactRepayments[DaysPastDue] > 90
)

Dynamic Report Title =
"Lending Performance — "
    & SELECTEDVALUE ( DimDate[FiscalYear], "All Years" )

Collection Health =
SWITCH (
    TRUE (),
    [Collection Efficiency %] >= 0.90, "● Healthy",
    [Collection Efficiency %] >= 0.75, "● Watch",
    "● Critical"
)
```

---

## Layer 5 — Month-over-Month Comparison

Prior-month value / delta / delta-% sets for KPI cards.

```dax
Disbursed Amount PM =
CALCULATE ( [Total Disbursed Amount], DATEADD ( DimDate[Date], -1, MONTH ) )

Disbursed Amount MoM Δ =
[Total Disbursed Amount] - [Disbursed Amount PM]

Total Loans PM =
CALCULATE ( [Total Loans Disbursed], DATEADD ( DimDate[Date], -1, MONTH ) )

Total Loans MoM % =
DIVIDE ( [Total Loans Disbursed] - [Total Loans PM], [Total Loans PM] )

Default Rate % PM =
CALCULATE ( [Default Rate %], DATEADD ( DimDate[Date], -1, MONTH ) )

Default Rate % MoM Δ =
[Default Rate %] - [Default Rate % PM]

Collection Efficiency % PM =
CALCULATE ( [Collection Efficiency %], DATEADD ( DimDate[Date], -1, MONTH ) )

Collection Efficiency % MoM Δ =
[Collection Efficiency %] - [Collection Efficiency % PM]
```

---

## Layer 6 — Year-over-Year Comparison

Prior-year value / delta / delta-% sets, used by the KPI card strip.

```dax
Total Loans LY =
CALCULATE ( [Total Loans Disbursed], SAMEPERIODLASTYEAR ( DimDate[Date] ) )

Total Loans YoY % =
DIVIDE ( [Total Loans Disbursed] - [Total Loans LY], [Total Loans LY] )

EMI Collected LY =
CALCULATE ( [Total EMI Collected], SAMEPERIODLASTYEAR ( DimDate[Date] ) )

EMI Collected YoY % =
DIVIDE ( [Total EMI Collected] - [EMI Collected LY], [EMI Collected LY] )

Default Rate % LY =
CALCULATE ( [Default Rate %], SAMEPERIODLASTYEAR ( DimDate[Date] ) )

Default Rate % YoY Δ =
[Default Rate %] - [Default Rate % LY]

Collection Efficiency % LY =
CALCULATE ( [Collection Efficiency %], SAMEPERIODLASTYEAR ( DimDate[Date] ) )

Collection Efficiency % YoY Δ =
[Collection Efficiency %] - [Collection Efficiency % LY]

NPA Ratio % LY =
CALCULATE ( [NPA Ratio %], SAMEPERIODLASTYEAR ( DimDate[Date] ) )

NPA Ratio % YoY Δ =
[NPA Ratio %] - [NPA Ratio % LY]
```

---

## Layer 7 — KPI Colour & Labels

Measures that drive conditional formatting. Colour measures return hex codes bound to a
visual's font colour via *Format by → Field value*. Label measures return an arrow glyph
plus a formatted caption. Direction is baked in per metric — for Default Rate and NPA
Ratio, a rising value returns red (bad); for the rest, rising returns green (good).

Palette: green `#16A34A` · red `#DC2626` · neutral grey `#6B7280`.

```dax
-- Pattern for a "good when up" metric (Disbursement, Loans, EMI Collected,
-- Collection Efficiency):
Disbursement YoY Color =
VAR Chg = [Disbursement YoY %]
RETURN
    SWITCH (
        TRUE (),
        ISBLANK ( Chg ), "#6B7280",
        Chg > 0, "#16A34A",
        Chg < 0, "#DC2626",
        "#6B7280"
    )

-- Pattern for a "bad when up" metric (Default Rate, NPA Ratio) — colours reversed:
Default Rate YoY Color =
VAR Chg = [Default Rate % YoY Δ]
RETURN
    SWITCH (
        TRUE (),
        ISBLANK ( Chg ), "#6B7280",
        Chg > 0, "#DC2626",
        Chg < 0, "#16A34A",
        "#6B7280"
    )

-- Arrow + caption label:
Disbursement YoY Label =
VAR Chg = [Disbursement YoY %]
RETURN
    SWITCH (
        TRUE (),
        ISBLANK ( Chg ), "●",
        Chg > 0, "▲ " & FORMAT ( Chg, "0.0%" ) & " vs LY",
        Chg < 0, "▼ " & FORMAT ( ABS ( Chg ), "0.0%" ) & " vs LY",
        "● 0.0% vs LY"
    )
```

Colour measures: `Disbursement YoY Color`, `Total Loans YoY Color`,
`EMI Collected YoY Color`, `Collection Efficiency YoY Color`,
`Default Rate YoY Color`, `NPA Ratio YoY Color`.

Label measures: `Disbursement YoY Label`, `Total Loans YoY Label`,
`Default Rate YoY Label`, `Collection Efficiency YoY Label`, `NPA Ratio YoY Label`.

---

## Layer 8 — Gauge Targets

Constant target/max measures for gauge visuals — kept as measures so a goal can be
changed in one place.

```dax
Collection Efficiency Target = 0.90
Collection Efficiency Max    = 1
NPA Ratio Target             = 0.05
NPA Ratio Max                = 0.20
On-Time Payment Target       = 0.85
On-Time Payment Max          = 1
```

---

## Calculated Columns

Used only as slicer / axis attributes (most logic lives in measures).

```dax
-- On FactLoanDisbursements AND FactRepayments
-- (the FactRepayments copy uses LOOKUPVALUE so it can filter repayment measures)
Loan Size Band =
SWITCH (
    TRUE (),
    [LoanAmount] < 100000,  "< 1 L",
    [LoanAmount] < 500000,  "1 L – 5 L",
    [LoanAmount] < 2000000, "5 L – 20 L",
    "20 L +"
)

-- On FactRepayments — numeric sort-by helper for the DPDBucket column.
-- Based on DaysPastDue (not the text bucket) to avoid a circular dependency.
DPDBucket Sort =
SWITCH (
    TRUE (),
    FactRepayments[DaysPastDue] = 0,  0,
    FactRepayments[DaysPastDue] <= 30, 1,
    FactRepayments[DaysPastDue] <= 60, 2,
    FactRepayments[DaysPastDue] <= 90, 3,
    4
)
```