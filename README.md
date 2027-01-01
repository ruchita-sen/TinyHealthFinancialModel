# Avante — FY27 Interactive Financial & Workforce Model

A single-file, zero-dependency interactive FY27 operating model dashboard for **Avante** (`Avante Dashboard.html`), built to connect bottom-up enterprise revenue, AI unit-economics COGS, location-weighted Opex controllership, and cash runway in one portable browser workbook.

**[Launch Live Dashboard →](https://ruchita-sen.github.io/avante-financial-model/)**

> **Disclaimer:** This financial model contains no Microsoft financial data. It is based on publicly available Avante data and modeling assumptions. Operating estimates use ending MRR as a monthly revenue planning proxy and do not represent booked GAAP revenue or a full cash-flow statement.

---

## FY27 Baseline Snapshot

Calculated from the embedded default assumptions (Jan–Dec FY27, USD):

| Metric | Baseline Value | Notes |
| --- | ---: | --- |
| **FY27 Modeled Revenue** | **$18,918.7K** | Sum of Jan–Dec ending MRR (proxy) |
| **FY27 Exit ARR (Dec)** | **$22,206.4K** | Dec ending MRR ($1,850.5K) × 12 |
| **FY27 COGS** | **$3,847.1K** | Includes Shared Ops reclassification |
| **FY27 Gross Profit** | **$15,071.6K** | Revenue minus COGS |
| **FY27 Gross Margin %** | **79.7%** | Revenue-weighted (`(Rev − COGS) / Rev`) |
| **FY27 Net Opex Spend** | **$17,823.3K** | Seattle ($14,027.0K) + NYC ($3,796.3K), excl. Shared Ops* |
| **FY27 Operating Profit / (Loss)** | **−$2,751.7K** | Crosses slight operating breakeven in Dec (+$1.8K) |
| **Blended Cost Per Head (CPH)** | **$319.7K** | $262.7K annual recurring + $57.0K one-time hiring |
| **Closing Workforce (Dec)** | **78** | 61 Seattle + 17 New York (up from 68 opening) |
| **Avg. Monthly Net Burn** | **$229.5K** | 12-month avg. of `max(0, −operating result)` |
| **Implied Cash Runway** | **131 mo** | `$30.0M` starting cash ÷ avg. monthly net burn |

*Subtotals and line items below reflect unrounded calculations and may differ slightly in the last decimal from rounded `$K` displays.*

---

## Dashboard Workspaces

The application is organized into four linked, keyboard-navigable tabs (also accessible via URL hashes):

### 1. Executive Summary (`#exec-summary`)
- **8 Headline KPIs:** FY27 Revenue, Gross Margin %, COGS, Net Opex Spend, Blended CPH, Closing Workforce, Avg. Monthly Net Burn, and Cash Runway.
- **FY27 Operating Statement:** Monthly (Jan–Dec) + full-year table reconciling Revenue, COGS, net Opex, and Operating Profit / (Loss).
- **5 Live SVG Charts** (each paired with a collapsible `Monthly values` data table):
  - Monthly MRR & MoM%
  - Monthly COGS & MoM%
  - Monthly Net Opex & MoM%
  - New Logos, Churn & Closing Customers
  - Net New MRR (green additions / red net losses; excludes opening-base repricing)

### 2. Revenue (`#revenue`)
- **Opening Balances:** Starting enterprise logos, starting employees touched, and derived rounded average employees per logo (`round(employees / logos)`).
- **Editable Monthly Drivers:** New enterprise logos added, lost enterprise logos (churn), and monthly ARPU per employee (`$ USD`).
- **Outputs:** Logo and employee roll-forwards, MRR bridge (beginning, new, lost, net new, ending), MoM% growth, FY27 Revenue, and December exit ARR. Closing customer/employee balances and gross new-logo additions feed automatically into **Margins / COGS**.

### 3. Margins & COGS (`#margins`)
- **Revenue & Gross Margin Roll-Up:** Linked monthly, quarterly (`Q1–Q4`), and `FY27` summary with revenue-weighted margins and consecutive-month percentage-point movement (`MoM pts`).
- **Editable Unit-Economics Inputs:** AI inference query costs, monthly query-cost efficiency decline, per-logo audit/trend costs, Vault ingestion cost, infra/egress rates, fixed + variable monitoring and HIPAA/SOC 2 costs, Shared Ops allocation %, and monthly employee interaction rates (preserving 25% Oct/Nov open-enrollment peaks).
- **Interactive COGS Model:** Expandable (`+` / `−`) formula rows showing the exact monthly calculation and underlying drivers for each line item.

**FY27 Baseline COGS Composition:**

| Group | Line Item | FY27 Total ($K) | Monthly Formula |
| --- | --- | ---: | --- |
| AI Inference for Carly | On-Demand Prompts | $126.9K | `Employees × Interaction% × Query Cost` |
| AI Inference for Ava | Audits, Trend/GLP-1 & Prompts | $239.6K | `Logos × ($100 + $100 + 100 × Query Cost)` |
| Vault & AI Infra | Vault Ingestion + Infra / Egress | $443.2K | `(Gross New Logos × $325) + (Employees × $0.08)` |
| Monitoring | AI Monitoring & Observability | $234.2K | `$6K + (Employees × $0.03)` |
| Security & EDI | Core HIPAA / SOC 2 Cloud & EDI | $504.3K | `$15K + (Employees × $0.06)` |
| Shared Ops | Allocated Operations Workforce | $2,299.1K | `Closing HC × Allocation% × Ops CPH ÷ 12` |
| **Total COGS** | | **$3,847.1K** | Sum of groups above (subtotals counted once) |

### 4. Opex & Workforce Planning (`#opex`)
- **CPH Analytics:** Category composition table (New York vs. Seattle vs. Total Blended), location-blended role economics bar chart, and filterable line-item CPH table (`Blended CPH`, `Seattle`, `New York`, or `All locations`) with full-dollar hover/focus tooltips.
- **Assumptions Panel:** Editable Seattle/NYC headcount split, role mix allocation (validated to sum to 100%), and discretionary per-head overrides (T&E, Morale, Training/L&D, and one-time Computer Hardware).
- **Headcount Forecast & Cost Plans:** Monthly hiring roll-forwards for Seattle and New York, net Opex MoM% multi-series chart, and monthly/quarterly/annual cost plans for Combined Avante (`#fy27-opex`), Seattle, and New York.

---

## Default Assumptions

| Module | Parameter | Default |
| --- | --- | --- |
| **Revenue** | Opening enterprise logos (Jan) | `75` (closing Dec: `103`) |
| | Opening employees touched (Jan) | `385,000` (closing Dec: `528,724`) |
| | Starting avg. employees / logo | `5,133` (rounded) |
| | FY27 gross new logos / churn | `+33` new / `−5` churn (`+28` net) |
| | Monthly ARPU (per employee) | `$3.50` across Jan–Dec |
| **COGS** | January cost per query | `$0.30` |
| | Monthly query-cost reduction | `1.5%` / month |
| | Employee interaction rate | `5%` (Jan–Sep, Dec); `25%` (Oct–Nov peaks) |
| | Scheduled audits / cost-trend analyses | `$100` each / logo / month |
| | On-demand Ava queries | `100` queries / logo / month |
| | Vault ingestion / AI infra egress | `$325` / new logo; `$0.08` / employee / mo |
| | Monitoring / Security (HIPAA, SOC 2) | `$6K + $0.03/emp`; `$15K + $0.06/emp` |
| | Shared Ops workforce allocation | `15%` of combined closing HC |
| **Opex & CPH** | Location split (Seattle / New York) | `80%` / `20%` |
| | Role mix (Eng / Sales / Ops / G&A) | `45%` / `30%` / `15%` / `10%` |
| | Discretionary annual per head | T&E `$2.0K`, Morale `$0.5K`, Training `$0.5K` |
| | One-time recruiting per hire | Bonus `$50K`*, Agency `$10K`*, Hardware `$3.0K` |
| | FY27 hiring plan (Jan → Dec) | `13` hires, `2` attrition, `1` termination (`68 → 78` HC) |

*\*New Hire Bonus ($50K) and Agency Fees ($10K) apply to Engineering, Sales/GTM, and Operations/CS only; G&A carries `$0` in those lines.*

---

## Key Modeling Design & Accounting Notes

- **Avoiding Double-Counting of Shared Ops:** Opex deducts 100% of Operations-role costs (both recurring and one-time hiring, weighted by the Opex role mix and opening HC) via a negative `Shared Ops*` reclassification row. COGS re-imports only recurring blended Operations CPH (`$204.4K/yr` at defaults), multiplied by combined closing HC and the independent `Shared Ops allocation` (`15%`).
- **Role & Location CPH Differences:** City CPH uses role-specific base payroll, bonus, benefits, stock comp, R&D AI inference (`$7K/yr` Eng vs. `$0.5K/yr` other roles), and SaaS licenses (`$5K/yr`). Seattle CPH (`$320.7K`) slightly exceeds NYC (`$315.9K`) in the baseline largely due to higher G&A compensation embedded in the Seattle column.
- **Lineage & Scope:** Data embedded from `Avante Financial Model.xlsx` (`Revenue` and `COGS` worksheets; imported `20 Nov 2026, 01:58`) with no live Excel link. Source categories marked `Vendor / Contractor Payroll` are noted as separate from the CPH schedule.
- **Known Simplifications:**
  - Ending MRR is used as the monthly revenue proxy (no ASC 606 bookings/deferred revenue lag).
  - Average monthly net burn treats profitable months (e.g., December `+$1.8K`) as `$0` burn; runway divides a static `$30.0M` starting cash balance by that average without working-capital, tax, capex, or financing timing adjustments.
  - Using rounded starting employees per logo (`5,133`) introduces a minor residual relative to opening `employees / logos` (`5,133.33...`).
  - January has no MoM% comparison on executive financial charts (Opex MoM% plots January at a `0%` baseline).

---

## Usage, Persistence & Portability

- **Run Locally (Offline-Ready):** Download `Avante Dashboard.html` and open it in any modern browser. All data, styles, and JavaScript are embedded—no server, build step, or internet connection required.
- **Auto-Save in Browser:** Edits persist automatically in `localStorage` under isolated module keys:
  - `avante-financial-dashboard:v1:<documentId>` (Opex & CPH)
  - `avante-financial-dashboard:margins:v1:<documentId>` (COGS)
  - `avante-financial-dashboard:revenue:v1:<documentId>` (Revenue)
- **Live Validation:** Invalid edits (e.g., role mix ≠ 100%, churn exceeding opening logos/employees, negative or out-of-range inputs) display inline alerts, block export, and preserve the last valid calculated state.
- **Export Snapshot:** Click **Download HTML** to generate a portable `Avante Dashboard.html` containing your current edited assumptions baked into the embedded JSON blocks with a fresh `documentId`.
- **Reset Controls:** Each editable tab includes an independent reset button restoring the values embedded in the HTML file without wiping changes in the other tabs.
