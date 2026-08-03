# Advanced Investment Operations & Hedge Fund Accounting Cheat Sheet

This is the kind of reference used by experienced professionals in hedge fund operations, fund accounting, and middle office. It focuses on **what happens daily**, **what to check**, **where things go wrong**, and **how to investigate**.

---

# 1. Daily Operational Workflow

```
Trade Execution
        ↓
Trade Capture
        ↓
Trade Matching
        ↓
Confirmation
        ↓
Settlement
        ↓
Position Update
        ↓
Cash Movement
        ↓
Pricing
        ↓
Corporate Actions
        ↓
Accruals
        ↓
NAV Calculation
        ↓
NAV Validation
        ↓
Investor Reporting
```

---

# 2. Investment Lifecycle

## Trade Date (T)

Portfolio manager buys security.

Example

Buy

```
1000 Apple shares

$220/share

Trade Value

$220,000
```

Checks

✓ Broker confirms

✓ OMS captured

✓ Correct account

✓ Correct currency

✓ Correct strategy

---

## Settlement Date (T+1/T+2)

Cash leaves account

Security arrives

Operations verifies

* Cash available
* Settlement instruction
* Custodian confirmation
* Counterparty confirmation

Common breaks

Missing SSI

Incorrect account

Wrong quantity

Wrong price

Wrong settlement date

---

# 3. NAV Formula

```
NAV

=

Assets

−

Liabilities

```

Per Share

```
NAV / Outstanding Shares
```

Assets

* Cash
* Equities
* Bonds
* Swaps
* Futures
* Options
* FX Contracts
* Receivables

Liabilities

* Payables
* Fees
* Taxes
* Financing
* Margin
* Expenses

---

# 4. Daily NAV Validation Checklist

### Cash

✓ Cash movement

✓ FX movement

✓ Interest

✓ Dividend

✓ Wire activity

---

### Positions

Verify

```
Internal Position

=

Custodian Position

=

Prime Broker Position
```

---

### Prices

Check

Bloomberg

Reuters

Administrator

Independent pricing vendor

Tolerance

Usually

```
0.5%

1%

or

materiality threshold
```

---

### FX Rates

Verify

Closing FX

Wrong FX

↓

Wrong NAV

↓

Wrong Investor Return

---

# 5. Daily Reconciliation

## Cash Recon

Internal Ledger

vs

Custodian

Investigate

Missing wire

Duplicate payment

Interest

Dividend

Fee

Margin

FX

---

## Position Recon

Internal

vs

Prime Broker

vs

Custodian

Investigate

Corporate Action

Failed settlement

Trade not booked

Wrong quantity

Wrong ISIN

Wrong CUSIP

---

## Trade Recon

Internal

vs

Broker

Compare

Price

Quantity

Commission

Currency

Trade Date

Settlement Date

Counterparty

---

# 6. Corporate Actions

Mandatory

Dividend

Stock Split

Merger

Spin-off

Interest Payment

Bond Redemption

Voluntary

Rights Issue

Tender Offer

Conversion

Election

Checks

Eligibility

Record Date

Pay Date

Ex-Date

Tax

FX

---

# 7. OTC Derivatives

Products

Interest Rate Swap

Credit Default Swap

FX Forward

FX Option

IRS

TRS

NDF

CDS

Swaptions

Variance Swaps

Barrier Options

---

Lifecycle

```
Trade

↓

Confirmation

↓

Collateral

↓

Daily MTM

↓

Coupon

↓

Reset

↓

Termination
```

---

Daily Checks

Counterparty

Notional

Rate

Spread

Index

Reset

Coupon

Valuation

Collateral

CSA

ISDA

---

# 8. Futures

Daily

Mark-to-Market

Margin

Variation Margin

Initial Margin

Watch

Contract Expiry

Roll

Settlement

Margin Calls

---

# 9. Options

Need

Strike

Expiry

Premium

Underlying

Exercise Style

Greeks

Delta

Gamma

Theta

Vega

Rho

Operations Focus

Premium settlement

Exercise

Assignment

Expiry

---

# 10. Swap Valuation

Components

Floating Leg

Fixed Leg

Discount Curve

Forward Curve

Accrued Interest

Net Present Value

Operations verifies

Independent pricing

Counterparty valuation

Tolerance

---

# 11. Pricing Sources

Priority

1 Bloomberg

2 Reuters

3 Exchange

4 Pricing Vendor

5 Broker Quote

6 Fair Value Committee

---

# 12. Hedge Fund Fees

Management Fee

Typically

```
2%
```

Performance Fee

Typically

```
20%
```

Need to know

High Water Mark

Hurdle Rate

Equalization

Series Accounting

Clawback

---

# 13. P&L Attribution

Daily

```
Opening NAV

+

Trading P&L

+

FX

+

Income

+

Corporate Actions

+

Fees

=

Closing NAV
```

---

# 14. Cash Break Investigation

Questions

Was wire processed?

Wrong value date?

FX issue?

Interest missing?

Dividend pending?

Margin movement?

Failed settlement?

Duplicate payment?

---

# 15. Position Break Investigation

Questions

Trade booked?

Corporate Action?

Settlement failed?

Stock split?

Transfer?

Custodian delay?

Prime broker issue?

---

# 16. Pricing Break Investigation

Questions

Wrong source?

Stale price?

Bad ticker?

Wrong exchange?

Wrong currency?

Bond accrued?

Vendor issue?

Manual override?

---

# 17. NAV Break Investigation

Largest drivers

Pricing

FX

Trade

Corporate Action

Fees

Income

Expenses

Cash

Accruals

Investor subscriptions

Investor redemptions

---

# 18. Common Risk Areas

Settlement Risk

Counterparty Risk

Liquidity Risk

Operational Risk

Market Risk

FX Risk

Valuation Risk

Model Risk

Compliance Risk

---

# 19. Important Daily Reports

Cash Report

Position Report

Trade Report

NAV Pack

Exception Report

Pricing Exception

Corporate Action Report

Margin Report

Collateral Report

Failed Trades

Aged Breaks

P&L Report

Investor Activity

---

# 20. Hedge Fund Terminology

| Term      | Meaning                                  |
| --------- | ---------------------------------------- |
| AUM       | Assets Under Management                  |
| NAV       | Net Asset Value                          |
| MTM       | Mark-to-Market                           |
| PB        | Prime Broker                             |
| Custodian | Holds fund assets                        |
| CSA       | Credit Support Annex                     |
| ISDA      | OTC derivative legal agreement           |
| TBA       | To Be Announced                          |
| DVP       | Delivery versus Payment                  |
| FOP       | Free of Payment                          |
| STP       | Straight Through Processing              |
| SSI       | Standard Settlement Instructions         |
| SWIFT     | Financial messaging network              |
| FIX       | Financial Information eXchange protocol  |
| T+1       | Settlement one business day after trade  |
| T+2       | Settlement two business days after trade |

---

# 21. Systems Used

### OMS

Charles River

Aladdin

ThinkFolio

SimCorp

---

### Portfolio Accounting

Geneva

Advent

Eagle

SimCorp Dimension

Multifonds

PAM

---

### Market Data

Bloomberg

Reuters

ICE

IDC

---

### Reconciliation

Duco

SmartStream

IntelliMatch

---

### Custodians

BNY Mellon

State Street

Northern Trust

Citi

J.P. Morgan

---

# 22. Advanced Excel Skills

Master these functions and tools:

* XLOOKUP / INDEX-MATCH
* SUMIFS, COUNTIFS
* IF, IFS, SWITCH
* Pivot Tables & Pivot Charts
* Power Query
* Power Pivot
* Dynamic Arrays (FILTER, SORT, UNIQUE)
* Conditional Formatting
* Data Validation
* Text functions (TEXTSPLIT, TEXTJOIN)
* Date functions (EOMONTH, WORKDAY)
* Macros (basic VBA)
* Error checking and reconciliation techniques

---

# 23. SQL Skills for Operations

Frequently used concepts:

```sql
SELECT
JOIN
LEFT JOIN
GROUP BY
ORDER BY
HAVING
CASE
COALESCE
UNION
```

Common tasks include:

* Finding failed trades
* Identifying duplicate records
* Matching cash movements
* Aggregating P&L
* Exception reporting
* Reconciling positions across systems

---

# 24. Interview Questions You Should Be Ready For

* Walk me through the lifecycle of a trade.
* How do you calculate and validate NAV?
* How would you investigate a cash break?
* What causes position reconciliation breaks?
* How are OTC derivatives valued?
* Explain the role of a prime broker.
* What are common corporate action processing risks?
* How do management and performance fees affect NAV?
* What controls ensure accurate fund accounting?
* How do you prioritize issues during an end-of-day NAV cycle?

---

## What Distinguishes Senior Professionals?

Beyond technical knowledge, senior analysts and managers are expected to:

* Diagnose NAV breaks quickly by tracing issues across trading, accounting, pricing, and settlements.
* Understand the end-to-end impact of a transaction rather than just a single process.
* Challenge pricing, accruals, or accounting entries when they appear inconsistent.
* Build and improve operational controls and automation.
* Communicate effectively with portfolio managers, traders, fund administrators, custodians, prime brokers, auditors, and technology teams.
* Analyze trends in operational exceptions and drive process improvements.

Mastering these areas will help you move beyond routine processing into higher-value operational oversight and leadership roles.
