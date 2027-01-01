# Tiny Health Financial Model

An interactive, bottom-up financial model and unit-economics dashboard exploring **Tiny Health's** FY26–FY27 trajectory across D2C testing, `Tiny+` memberships, `Powered by Tiny` enterprise B2B, and the **$5M Microbiome Research Program**.

**[View Live Dashboard →](https://ruchita-sen.github.io/TinyHealthFinancialModel/)**

> **Disclaimer:** This is an independent, illustrative outside-in model built strictly from publicly available information and stated modeling assumptions. Tiny Health does not publicly disclose revenue, margins, headcount, or internal cost structures; all financial projections, pricing blends, and unit-cost figures are hypothetical estimates designed to demonstrate financial architecture and scenario modeling—not actual company financials.

---

## Company Snapshot (Public Context, Dec 2026)

- **Founded / HQ:** 2020 (launched 2022) · Austin, Texas
- **Leadership:** Cheryl Sew Hoy (Co-founder & CEO), Donald Koo (Co-founder, Technology), Dr. Elisa Song (Chief Medical Officer), Kimberley Sukhum, PhD (Chief Science Officer)
- **Funding:** $33M oversubscribed Series B led by B Capital (announced September 2026), bringing total funding to **$46M** alongside Black Opal Ventures, Denver Ventures, Pave Health Ventures, Alumni Ventures, Gaingels, Pari Passu Ventures, Spero Ventures, TheVentureCity, and Overwater Ventures
- **Platform & Moat:** Shotgun metagenomic sequencing (120,000+ genomes down to strain level), age-stratified developmental reference models, and **TinyAI** trained on nearly 200,000 longitudinal gut and vaginal microbiome profiles
- **Traction & Clinical Proof:** 6,000+ practitioners, 47 enterprise partners, `Powered by Tiny` B2B growing 4x YoY (with adult testing volume surpassing pediatric), 4 peer-reviewed scientific publications (including *Infant Restore* in *Pediatric Allergy and Immunology*, 2025), and a second RCT underway
- **Research Initiative:** **$5M Microbiome Research Program** announced alongside Series B and opened for rolling applications in December 2026 ([tinyhealth.com/MRP](https://www.tinyhealth.com/MRP)), providing clinical/academic/enterprise partners with shotgun metagenomic sequencing, bioinformatics, longitudinal dataset access, and scientific guidance

---

## Model Overview & Tabs

Built as a self-contained, single-file interactive web app (`index.html`) with embedded FY26 and FY27 datasets and real-time recalculation across five views:

| Tab | What It Models |
| :--- | :--- |
| **Exec Summary** | Consolidated P&L KPIs, growth vs. profitability profile, and headline FY26–FY27 bridges |
| **Revenue** | Bottom-up kit volumes and revenue recognition across D2C one-time tests, `Tiny+` multi-shipment subscriptions (with deferred revenue mechanics), and B2B (`Powered by Tiny`) |
| **Margins** | Per-kit and total COGS breakdown—sequencing, lab diagnostics, 3PL pick-and-pack/storage, postage, bioinformatics/AI compute & storage, coaching, payment gateway fees, and allocated shared operations |
| **Opex / Workforce** | Department-level headcount ramp, compensation per head (CPH), recruiting/onboarding one-time costs (bonuses, agency fees, hardware), marketing, and recurring G&A overhead |
| **Microbiome Research (FY27)** | Dedicated tracking for the $5M Microbiome Research Program, modeled as incremental **R&D OpEx** rather than COGS to keep core commercial gross margins unskewed and avoid double-counting internal platform time |

**Cross-Year Continuity:** FY27 January volumes link directly from FY26 December via `hasLinkedJanuary` so multi-year projections roll forward seamlessly without manual duplication.

---

## Headline Modeled Baseline (Illustrative)

| Metric | FY26 (Baseline Context) | FY27 (Modeled Projection) |
| :--- | :---: | :---: |
| **Total Kits Shipped** | ~140K | ~237K |
| **GAAP Revenue** | ~$21.6M *(~$22M bookings)* | **$45.3M** |
| **COGS** | — | **$25.0M** |
| **OpEx** | — | **$31.9M** |
| **Research Program Deployment** | — | **$1.7M** *(of $5.0M commitment)* |

### Key Pricing Assumptions
- **D2C One-Time Test:** `$210` blended net realized price *(vs. ~$249 public retail baseline list price, HSA/FSA eligible)*
- **D2C `Tiny+` Subscription:** `$360` blended net realized price *(vs. ~$399/yr public retail list price)*
- **B2B (`Powered by Tiny`):** `$199` blended wholesale/partner price per test
- **Channel Mix Baseline:** 50/50 D2C vs. B2B directional mix

---

## Core Accounting & Modeling Choices

1. **Multi-Shipment Subscription Revenue:** `Tiny+` subscriptions include baseline testing and retests, requiring separation between upfront bookings/cash flow and recognized GAAP revenue across fulfillment windows.
2. **Research Program Classification:** Incremental cash costs for the $5M Microbiome Research Program are classified under **R&D OpEx** (not COGS), excluding internal platform labor already captured in OpEx headcount to prevent double-counting.
3. **Shared Operations Allocation:** A `15%` allocation (`sharedOpsAllocation`) reclassifies a portion of Operations headcount cost out of OpEx and into COGS to reflect direct fulfillment/customer-support delivery burden.
4. **Payment Processing Fees:** Modeled at a `4%` `gatewayRate` across both years (with an additional per-transaction fixed fee parameter configurable by year).

---

## Known Editable Placeholders & Simplifications

Because this dashboard doubles as an interactive sandbox, several baseline seeds are set conservatively or as easy-to-override placeholders in `index.html`:

- `storagePerMonth` is seeded at `$1` (FY26) and `$2` (FY27) flat per month—replace with actual 3PL pallet/bin storage schedules when calibrating with real data.
- `recurringOpexRates` sets Legal, Insurance, and Compliance at `$100K/month` each plus `$100K/year` Accounting (`$3.7M/year` combined).
- `gatewayFeePerTransaction` is `$5/kit` in FY26 and `$0/kit` in FY27 (on top of the `4%` variable rate).
- Shared Ops OpEx reclassification uses **opening** headcount (including one-time hiring costs), whereas the COGS add-back applies `15%` to **closing** headcount × recurring CPH only—worth aligning if reconciling to exact penny tie-outs.

---

## Repository Structure & Usage

```text
TinyHealthFinancialModel/
├── index.html   # Complete self-contained dashboard (UI, logic, embedded FY26/FY27 data)
└── README.md    # Methodology, public context, assumptions, and disclaimers
