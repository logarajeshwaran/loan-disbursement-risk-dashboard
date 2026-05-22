# Loan Disbursement & Risk Dashboard

An end-to-end Power BI analytics solution for a fintech lending portfolio — covering
loan disbursement, credit risk, collections, and branch/officer performance. Built on a
star-schema semantic model with 65 DAX measures organised into 8 logical layers.

> **Data note:** This project uses a **synthetic dataset** generated for demonstration
> and learning purposes. It contains no real customer, financial, or institutional data.
> Some metrics (e.g. default rate) are intentionally stressed and are not representative
> of a real lending book.

---

## Overview

The report analyses two fact tables — loan disbursements and EMI repayments — against
five shared dimensions. It demonstrates a complete BI workflow: data modelling,
relationship design (including role-playing dimensions), layered DAX measure development,
time intelligence, and multi-page interactive reporting.

| | |
|---|---|
| **Tool** | Power BI Desktop |
| **Model** | Star schema — 2 fact tables, 5 dimensions |
| **Measures** | 65 DAX measures across 8 layers |
| **Rows** | ~25,000 loans · ~136,000 repayment records |
| **Date range** | 2022 – 2024 (calendar + Indian fiscal year) |

---

## Data Model

A classic star schema. Both fact tables connect to shared dimensions via single-direction
(many-to-one) relationships.

**Fact tables**
- `FactLoanDisbursements` — one row per loan (amount, interest rate, tenure, status)
- `FactRepayments` — one row per scheduled EMI (scheduled vs paid, days past due)

**Dimensions**
- `DimCustomer` · `DimProduct` · `DimBranch` · `DimLoanOfficer` · `DimDate`

**Modelling techniques applied**
- `DimDate` marked as the official date table (enables time intelligence)
- **Role-playing dimension** — `DimDate` joins `FactRepayments` on both *DueDateKey*
  (active) and *PaymentDateKey* (inactive), activated on demand via `USERELATIONSHIP`
- Surrogate keys hidden from Report view for a clean field list
- Dedicated `_Measures` table for measure organisation
- Calculated columns (`Loan Size Band`, `DPDBucket Sort`) used only as slicer/axis
  attributes, with numeric sort-by helpers

---

## Report Pages

**1. Lending Performance Overview** — headline KPI cards with YoY comparison and
colour indicators, monthly disbursement trend, disbursement by region, product mix.

**2. Credit Risk Analysis** — default rate by risk segment and product, credit score
vs loan amount scatter, DPD bucket distribution, NPA ratio card and gauge.

**3. Collections Performance** — collection efficiency by due date vs payment date,
on-time payment gauge, product × DPD aging matrix, customers-at-risk, collections by
branch, and efficiency by loan size band.

**4. Branch & Officer Performance** — branch ranking table, officer disbursement vs
default comparison, region slicer driving the page, decomposition tree on total
disbursement.

---

## DAX Measure Layers

Measures are organised into 8 display folders. Full definitions in
[`dax/measures.md`](dax/measures.md).

| Layer | Theme | Examples |
|---|---|---|
| 1 | Volume | Total Disbursed Amount, Total Loans Disbursed, Active Customers |
| 2 | Risk & Quality | Default Rate %, NPA Ratio %, Collection Efficiency % |
| 3 | Time Intelligence | YoY %, YTD (fiscal), MoM %, Rolling 3-Month |
| 4 | Advanced Patterns | USERELATIONSHIP, RANKX, ALLSELECTED ratio-to-parent, SWITCH |
| 5 | MoM Comparison | Prior-month value, delta, delta % |
| 6 | YoY Comparison | Prior-year value, delta, delta % |
| 7 | KPI Colour | Conditional-formatting colour + arrow-label measures |
| 8 | Gauge Targets | Target / max measures for gauge visuals |

---

## Skills Demonstrated

- Star-schema data modelling and relationship design
- Role-playing dimensions with `USERELATIONSHIP`
- Time intelligence — fiscal-year-aware YTD, YoY, MoM, rolling windows
- Advanced DAX — `RANKX`, `ALLSELECTED`, `SUMX`, `SWITCH`, dynamic titles
- Measure-driven conditional formatting (colour and label measures)
- Multi-page interactive report design with cross-filtering slicers

---

## How to View

- **Live report:** _(add your Publish-to-web link here once published)_
- **Power BI file:** download [`pbix/Loan_Disbursement_Risk_Dashboard.pbix`](pbix/)
  and open in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free)
- **Screenshots:** see [`docs/screenshots/`](docs/screenshots/)

---

## Repository Structure

```
loan-disbursement-risk-dashboard/
├── README.md
├── .gitignore
├── pbix/        Power BI report file
├── data/        synthetic source data (optional)
├── docs/        screenshots and documentation
└── dax/         DAX measure documentation
```

---

## License

Released under the MIT License. The synthetic dataset is free to reuse.