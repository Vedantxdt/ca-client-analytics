# CA Client Analytics — GST Compliance, Fee Collection & Client Risk Dashboard

**Stack:** SQL (SQLite · CTEs · window functions) · Python (pandas) · Tableau · HTML/SVG dashboard

An end-to-end data analytics system built during my Data Analyst internship
at **P P Mali & Associates** (CA firm, Nerul, Jun–Dec 2026). It replaces manual
spreadsheet tracking for a 120-client CA-firm portfolio with one pipeline:
client records → Python cleaning → SQL analytics → dashboard → monthly review.

> **Data note:** the dataset is synthetic/sample data generated to mirror real
> CA-firm workflows (client types, GST due dates, TDS, fee ageing). No real
> client data is included. Every number below is computed from this project
> dataset by the scripts in this repo (`outputs/kpis.json`,
> `outputs/kpis_extended.json`).

## Dashboard views

### 1. GST Compliance
![GST Compliance dashboard](dashboard-screenshot-1.png)

### 2. Fee Collection & Client Risk Scoring
![Fee Collection and Client Risk dashboard](dashboard-screenshot-2.png)

### 3. TDS, ITR Readiness & Revenue Forecast
![TDS, ITR and Revenue Forecast dashboard](dashboard-screenshot-3.png)

## Architecture

```
Excel / CSV client records
        │
        ▼
Python (pandas) — cleaning, validation, KPI computation   analysis.py
        │
        ▼
SQL (SQLite) — 10 analytical queries                      sql/queries.sql
  joins · CTEs · RANK() · NTILE() · rolling averages
        │
        ▼
Dashboard — Tableau workbook + HTML views                 tableau/ · dashboard*.html
        │
        ▼
Monthly client review — late filers, ageing, risk bands
```

## Modules

| Module | What it does |
|---|---|
| **GST Compliance** | Monthly on-time filing % with rollout marker, compliance score by client type, chronic late-filer detection |
| **Fee Collection & Ageing** | Outstanding trend, collection-vs-billing %, ageing buckets (current / 1–30 / 31–60 / 60+ days) |
| **Client Risk Scoring** | Risk bands from average compliance score (High < 65 · Medium 65–75 · Low 75+), churn-risk watchlist |
| **TDS & ITR Tracking** | Monthly/quarterly TDS totals, ITR-ready clients (Dec compliance score 75+) |
| **Revenue Forecast** | Monthly client revenue with 3-month linear-trend forecast |
| **Industry Performance** | On-time % and compliance by industry (10 industries) |

## Data model

**`clients`** — one row per client (120 rows)
`client_id · client_name · client_type (Proprietor/Company/LLP) · industry · city · onboarded_on · base_revenue_inr · monthly_fee_inr`

**`monthly_records`** — one row per client-month (1,440 rows)
`client_id · month · revenue_inr · invoices_count · gst_due_date · gst_filed_date · gst_delay_days · gst_on_time · tds_amount_inr · fees_billed_inr · fees_collected_inr · payments_outstanding_inr · payment_delay_days · compliance_score`

- 120 clients: 53 proprietors, 42 companies, 25 LLPs · 10 industries · 8 Navi Mumbai locations
- 12 months (Jan–Dec 2026), generated reproducibly with a seeded script (`generate_data.py`)

## KPI definitions

| KPI | Definition |
|---|---|
| On-time filing % | filings with `gst_delay_days = 0` ÷ total filings |
| Compliance score | 0–100 per client-month (filing timeliness + payment behaviour) |
| Fee outstanding | cumulative billed − collected, per client |
| Ageing bucket | outstanding grouped by `payment_delay_days` |
| Collection % | fees collected ÷ fees billed in the month (>100% = backlog recovery) |
| Risk band | full-year average compliance score: High < 65, Medium 65–75, Low 75+ |
| ITR-ready | December compliance score ≥ 75 |
| Revenue forecast | linear regression on H2 monthly revenue, projected 3 months |

## Results (computed from the project dataset)

| Metric | Result |
|---|---|
| Clients tracked | 120 (53 proprietors, 42 companies, 25 LLPs) |
| GST filings processed | 1,440 |
| Invoices processed | 92,907 |
| Client revenue tracked | ₹266.0 crore (H1 ₹132.1 Cr → H2 ₹133.9 Cr) |
| TDS tracked | ₹213.7 lakh (Q1 ₹48.2 L · Q2 ₹56.2 L · Q3 ₹55.1 L · Q4 ₹54.3 L) |
| On-time GST filing | 57.4% (H1) → 76.7% (H2) → 86.7% (Dec) |
| Late filings | 307 (H1) → 168 (H2), **45.3% reduction** |
| Average filing delay | 5.2 → 3.1 days |
| Compliance score | 67.4 (H1) → 78.6 (H2) |
| Fee outstanding | ₹13.63 lakh (Jun) → ₹3.2 lakh (Dec), **76.5% lower** |
| Fees billed / collected | ₹138.9 lakh / ₹135.7 lakh (97.7%) |
| ITR-ready clients | 109 of 120 (90.8%) |
| Risk bands | 16 High · 50 Medium · 54 Low · 15 on churn-risk watchlist |
| Revenue forecast | Jan 2027 ≈ ₹19.96 Cr (linear trend on H2) |
| Time saved (estimate) | ~420 hours in H2 (45 → 10 min per filing) |

## SQL highlights (`sql/queries.sql`)

10 analytical queries on SQLite, outputs saved in `outputs/`:

- Monthly GST on-time % with 3-month rolling average (`OVER … ROWS BETWEEN`)
- Top clients by revenue with `RANK()` and share-of-total window calculation
- Chronic late filers and fee-outstanding ageing buckets
- Churn-risk watchlist (weak H2 compliance + fees outstanding)
- Client compliance ranking within type (`RANK() PARTITION BY`, `NTILE`)
- H1 vs H2 before/after comparison of the July process rollout

## Tableau workbook

`tableau/CA_Client_Analytics.twb` + the CSVs it reads are in `tableau/`.
Open the `.twb` in Tableau Desktop or Tableau Public; if Tableau asks to
locate the data, point it at the `tableau/` folder (`clients.csv`,
`monthly_records.csv`). See `tableau/README.md`.

## How to run

```bash
python3 generate_data.py     # data/clients.csv, data/monthly_records.csv
python3 run_sql.py           # ca_analytics.db + outputs/*.csv
python3 analysis.py          # outputs/kpis.json, outputs/insights.md
python3 build_dashboard.py   # dashboard.html — open in any browser
```

## Skills

SQL (joins, CTEs, window functions) · Python (pandas, data validation, KPI
design, forecasting) · Tableau dashboard design · GST/TDS domain knowledge ·
Excel-to-automation workflow thinking

---

## LinkedIn Projects-section draft (for review)

**Title:** CA Client Analytics — GST Compliance & Fee Collection Dashboard

**Description:**
Built during my Data Analyst internship at P P Mali & Associates (CA firm,
Nerul). Modelled a 120-client portfolio over 12 months (1,440 GST filings,
92,907 invoices) and built the full analytics pipeline: SQL queries with
CTEs and window functions for compliance tracking, late-filer detection and
fee-outstanding ageing; Python (pandas) for KPI computation; and a
Tableau-style dashboard for monthly monitoring. In the project dataset,
on-time GST filing improved from 57.4% (H1) to 86.7% (Dec), late filings
dropped 45%, and fee outstanding fell 76% after ageing-based follow-ups.
Tools: SQL, Python, pandas, Tableau-style dashboarding, Excel.

*(Dataset is synthetic, modelled on CA-firm workflows — no real client data.)*
