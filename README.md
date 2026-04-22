# CPG Sales Effectiveness Dashboard (Canada)

An interactive Streamlit dashboard simulating a Canadian CPG sales team's performance across **5 reps**, **8 major retail accounts**, and **12 SKUs** over a 26-week period. Designed to surface the kind of field sales, trade spend, and distribution insights that matter in a CPG sales management role.

Built to answer the question CPG sales directors ask every week: *where is performance breaking down, and what do we do about it?*

---

## What It Does

- Tracks **rep-level revenue, fill rate, and trade spend %** across territories
- Monitors **field execution** — planogram compliance, display compliance, OOS incidents, and perfect store scores
- Calculates **promo ROI at the SKU × account level** to surface trade spend efficiency vs. baseline
- Measures **SKU distribution % and velocity** to identify new listing opportunities
- Tracks **vendor scorecard trends** (OTIF, fill rate, invoice accuracy) by retail account

---

## Dashboard Tabs

| Tab | What You See |
|---|---|
| **Sales Performance** | Rep revenue ranking, monthly trend, territory map, account breakdown |
| **Field Execution** | Visit frequency, planogram & display compliance, perfect store score by rep |
| **Trade & Promotions** | Promo ROI by account, trade spend %, incremental revenue vs. baseline |
| **Distribution & Velocity** | SKU distribution % across accounts, velocity per store per week |
| **Vendor Scorecards** | OTIF, fill rate, invoice accuracy trends by retail account (monthly) |

---

## 5 Business Scenarios Baked Into the Data

The simulated dataset intentionally embeds realistic CPG sales challenges:

| Scenario | What Happens | Where to Find It |
|---|---|---|
| **A — Revenue Concentration** | Sarah Mitchell drives 67% of total revenue ($4.0M of $5.96M) | Sales Performance tab |
| **B — Walmart OTIF Decline** | Walmart OTIF drops from 95.8% → 88.4% over 26 weeks (below the 98% threshold) | Vendor Scorecards tab |
| **C — Trade Spend Inefficiency** | Loblaws: 22% trade spend, 1.17x ROI. Metro: 12% trade spend, 4.73x ROI | Trade & Promotions tab |
| **D — Distribution Gap** | HydraBoost is the #1 velocity SKU but only listed in 5 of 8 accounts | Distribution & Velocity tab |
| **E — Field Execution Gap** | Marc Dupont: 59.8% perfect store score vs. 76.4% team average; 2.7x avg OOS incidents | Field Execution tab |


---

## Key Metrics Explained

**Fill Rate** — units fulfilled / units ordered × 100. Measures supply chain reliability.

**OTIF (On-Time In-Full)** — the retailer scorecard metric. Walmart's threshold is 98%; accounts below 95% face financial chargebacks.

**Perfect Store Score** — composite field execution index combining planogram compliance, display compliance, and OOS incidents. Scored 0–100.

**Promo ROI** — calculated at SKU × account level:
```
incremental_rev = promo_week_revenue − (avg_baseline_weekly_rev × promo_weeks)
promo_roi       = incremental_rev / promo_spend
```
Comparing each promoted SKU against its own non-promo baseline at the same account (not an aggregate baseline) prevents inflated ROI from high-velocity SKUs masking weak performers.

**Trade Spend %** — trade_spend_CAD / gross_revenue × 100. Industry benchmark: 10–15% for efficient accounts.

---

## Simulated Data Details

| Dimension | Details |
|---|---|
| Reps | Sarah Mitchell (R01), James Park (R02), Alice Chen (R03), Robert Davis (R04), Marc Dupont (R05) |
| Accounts | Walmart, Shoppers Drug Mart, Loblaws, Costco, Metro, No Frills, Sobeys, Zehrs |
| SKUs | 12 across Skincare (HydraBoost, GlowSerum, SunShield, NightRepair) and Haircare (ShineBoost, CleanFresh, ThickGrow, ScalpCare) and Personal Care (LipLock, HandSilk, FreshGuard, SilkSmooth) |
| Period | Jan 6 — Jun 28, 2025 (26 weeks) |
| Geography | Ontario, Quebec, Western Canada, Atlantic Canada |

