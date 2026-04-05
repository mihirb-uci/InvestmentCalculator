# Technical Requirements Document

## Retirement & Investment Tracking Application

This document specifies a web application for tracking retirement accounts and stock performance over time, managing usable cash from employment-derived paychecks, and surfacing portfolio-level summaries and forward-looking projections. The experience should mirror real-world constraints (account types, contribution limits, tax treatment, and market mechanics) as closely as practicable.

**Application structure (navigation):** A global navigation bar exposes: **Overall Investments**, **Current Positions**, **Retirement Accounts**, **Add Paycheck**, and **User Profile**.

**Core user flows (summary):**

- **Add Paycheck:** Paychecks are auto-generated from **User Profile** employment data (one-time per employer when employment history is completed). Users add a paycheck for the year via a “+” control, which moves that paycheck’s net (or designated) amount into **Usable Funds** and rolls it into the overall account balance. Optional flows may surface non-recurring compensation as distinct actions (e.g., Add Stock, Add Sign-on Bonus, Add Relocation Stipend, Add Performance Bonus) with rules for how each affects Usable Funds.
- **Current Positions:** Users buy and sell **individual US publicly traded stocks** using Usable Funds; live or periodic pricing updates positions and supports realized profit/loss on sale. A holdings table supports drill-down for details; aggregate performance over time should resemble brokerage-style P/L views (e.g., Fidelity-like).
- **Retirement Accounts:** Each user may have **at most one 401(k)** and **at most one Roth IRA**. Contributions and trading use Usable Funds; investments are restricted to vehicles appropriate to each account (e.g., **ETFs** and other instruments traditionally allowed in real plans). Buying and selling behave analogously to Current Positions, with **growth and tax treatment** modeled per account rules. **No withdrawals** from retirement accounts in scope—only contributions, purchases, and sales within the account.
- **Overall Investments:** Shows **total account value** (cash in positions plus retirement holdings), **month-over-month profit/loss** with a chart, and a **prediction** area where users choose a **time horizon** (days through years) and see projected growth per holding and in aggregate, with expected ending value and P/L based on modeled trends.
- **User Profile:** Profile image upload; **Employer History** with salary and benefits metadata used for paycheck generation, tax estimates, and 401(k) employer match.

---

## Database Schema

Persistent storage should retain all user-owned data (e.g., **MySQL** or equivalent relational database). The logical schema should support at least the following areas:

- **Users:** Identity keyed to the authentication provider; link to profile and preferences.
- **User profiles:** Display name, profile picture (file reference or blob storage pointer), and any fields needed for tax residence (e.g., default city/state if not only employer-scoped).
- **Employer history:** One row (or versioned record) per employment period with **start date**, **end date**, **location (city, state)**, **base salary (required)**, **sign-on bonus (required)**, **stocks (required)**, **relocation stipend (optional)**, **performance bonus (optional)**, **401(k) match** expressed as **percentage of base salary**, and employer name or identifier. Constraints should enforce required vs. optional fields per product rules.
- **Paychecks:** Generated in bulk for the employment span (e.g., full year or pay-period-accurate schedule) with **pay date**, **gross/net amounts**, **employer reference**, **jurisdiction/tax context**, and status (e.g., pending vs. added to Usable Funds). Association to the employment record that produced them. **One-time generation** per completed employer history entry—no duplicate full regeneration unless explicitly specified by a future rule.
- **Compensation events (optional normalization):** Separate entities or types for sign-on, equity grants, relocation, and performance bonuses if they are surfaced as discrete “Add …” actions in Add Paycheck, each with amounts, tax treatment metadata, and linkage to Usable Funds when claimed.
- **Cash and balances:** **Usable Funds** (or cash ledger) as the spendable balance for brokerage-style activity; optional ledger entries for audit (credits from paychecks and debits for purchases).
- **Brokerage positions (Current Positions):** Holdings of individual stocks—symbol, quantity, cost basis, acquisition lots if needed for tax accuracy, last known price snapshot timestamp.
- **Retirement accounts:** At most one **401(k)** and one **Roth IRA** per user; account type enum; cash balance within each plan; rules flag for allowed instrument types (ETFs / plan-appropriate funds).
- **Retirement holdings:** Positions within each retirement account (ETFs/funds), with same trading and valuation needs as brokerage positions but different tax and limit rules.
- **Transactions:** Buy/sell records for brokerage and retirement (price, quantity, fees, timestamp) to support P/L, history, and tax reporting logic.
- **Aggregates / snapshots (optional):** Time-series or monthly rollup of total portfolio value and P/L for charts without recomputing full history on every request.
- **Prediction / model outputs (optional):** Cached parameters or last-run forecasts per symbol and horizon to limit recomputation cost.

---

## Authentication

- Users **sign in through a dedicated authentication service** (OAuth/OIDC, managed IdP, or similar—exact provider TBD). The application stores only what is needed to map the authenticated subject to the internal **user** record and session.
- All persisted financial and profile data must be **scoped to the authenticated user**; APIs must enforce authorization on every mutating and sensitive read operation.
- Session handling, token refresh, and secure transport (HTTPS) are required. Profile picture upload must be validated (type, size) and stored securely with access controlled by the same user boundary.

---

## API Integrations

- **Market data (US equities):** A **finance or market data API** must support (1) **search** across US publicly traded stocks by symbol or name, (2) **current or near-real-time quotes** for pricing open positions and executing notional buy/sell, and (3) **historical price series** for charts, performance, and prediction models.
- **ETFs / funds (retirement):** The same or complementary APIs should resolve symbols and prices for **ETFs** (and other allowed retirement instruments) with the same freshness requirements as stocks where applicable.
- **Tax and withholding:** Integration with **tax bracket, rate, or calculation APIs** (federal and, where specified, state/local) to estimate withholdings and after-tax amounts on **base salary and all compensation types** listed in the profile. Fallback or documented assumptions apply where APIs do not cover every edge case.
- **Predictions (optional augmentations):** For the Overall Investments forecast, the system may combine historical price/volatility from market APIs with **news, filings, or sentiment** sources if product chooses sentiment or fundamental overlays—implementation may start with **trend/statistical models on historical API data** and extend to external text or analytics APIs later.

External API keys, rate limits, and caching strategy should be documented in implementation; failures should degrade gracefully (e.g., stale last price with user-visible timestamp).

---

## Calculation Logic

- **Paycheck generation:** From each employer history record, derive **pay periods** over the stated employment range and compute **per-paycheck gross, deductions, and net** using current tax rules and API-fed brackets where possible. Include handling for **all compensation components**: base pay, sign-on bonus, stock compensation, relocation stipend, and performance bonus—each with **realistic tax treatment** (ordinary income, supplemental withholding rules, or documented approximations where law is ambiguous). Output paychecks ready for the **Add Paycheck** queue with date, employer, amounts, and labels.
- **Routing to Usable Funds:** Define explicit rules for when net pay and each bonus type appear as a standard paycheck line vs. a separate “Add …” action, and how each **increases Usable Funds** when the user confirms.
- **Usable Funds and trading:** **Purchases** decrease Usable Funds by trade cost (including fees if modeled); **sales** credit Usable Funds after **realized gain/loss** is computed. **Positions** revalue with **current market prices** from the market API on a defined refresh cadence.
- **Profit and loss:** Track **cost basis** and **realized P/L** on sales; show **unrealized P/L** on open positions. **Current Positions** and **Retirement** each expose position-level and roll-up P/L; **Overall Investments** aggregates **month-over-month** P/L for graphing.
- **Capital gains taxes:** On taxable sales (brokerage / non-retirement), apply **realistic capital gains** logic (short- vs. long-term holding periods, rates aligned to income brackets or documented assumptions) so post-tax proceeds to Usable Funds reflect policy intent.
- **401(k):** Enforce **annual contribution limits** (employee deferral and total where applicable). **Employer match** uses **company-specific match percentage** from User Profile (and salary/base as specified), applied on user **401(k) contributions** up to plan limits. Growth and tax deferral inside the 401(k) follow **pre-tax deferral** conventions; no in-scope distributions.
- **Roth IRA:** Enforce **contribution limits** and income-related phase-outs if modeled. Include **mega backdoor Roth** limits and mechanics (after-tax 401(k) contributions and in-plan Roth conversion or in-plan Roth rollover caps) as separate limit and flow rules consistent with IRS guidance used for the product year.
- **Retirement account investing:** Restrict instruments to **ETFs** (and traditionally allowed alternatives). **Tax treatment** of gains inside Roth vs. traditional 401(k) must differ correctly (e.g., qualified Roth growth not taxed at distribution; traditional tax-deferred growth—without modeling withdrawals, focus on labeled tax character of balances and accruals if shown).
- **Employer match timing:** When the user adds money to the 401(k), calculate and credit **employer match** according to profile rules up to applicable limits.
- **Overall Investments summary:** **Total value** = brokerage positions (at market) + retirement account values + any uninvested cash buckets defined by the product. **Historical monthly P/L** from snapshots or recomputed series.
- **Predictions:** For each stock (Current Positions) and each ETF (retirement), build a **projection model** from **historical data** (and optional sentiment or fundamentals). User-selectable **horizon** (days to years) drives **per-instrument projected paths**, **aggregate ending value**, and **expected profit/loss** vs. current invested amounts. Methodology should be documented (e.g., statistical forecast, Monte Carlo, or blended heuristics) and clearly **non-guaranteed** in the UI.

All monetary and tax calculations should aim for **high fidelity to real-world rules** for the jurisdictions and tax years in scope, with explicit documentation of simplifications where full precision is not feasible.
