AI Financial Analyst — Mexican Banking Report

An end-to-end analytics project that turns public data from Mexico's banking regulator (CNBV) into an executive dashboard and an AI-generated executive commentary.

Which banks grew their loan book? Who got worse on non-performing loans? Is each bank's reserve coverage strong enough? Why does it matter?

What it does
Extract — downloads monthly public data for commercial banks (banca múltiple) from the CNBV Information Portfolio.
Transform — cleans and reshapes the data with Python (pandas) and SQL into a tidy, bank × month table.
Analyze — computes the key credit KPIs per bank:
Loan portfolio (total loans) and real / nominal year-over-year growth
NPL ratio (IMOR) = non-performing loans / total loans
Coverage ratio (ICOR) = loan-loss reserves / non-performing loans
Visualize — publishes an interactive dashboard on Tableau Public.
Narrate — sends the KPI table to the Claude API, which writes a short executive summary: winners, laggards, risk flags and why they matter.
Architecture
CNBV (public Excel/CSV)
        │
        ▼
 src/extract.py   ──►  data/raw/
        │
        ▼
 src/transform.py + sql/  ──►  data/processed/kpis_bank_month.csv
        │                               │
        ▼                               ▼
 Tableau Public dashboard       src/commentary.py (Claude API)
                                        │
                                        ▼
                               reports/executive_summary_YYYY-MM.md
Repository structure
ai-financial-analyst/
├── data/
│   ├── raw/            # original CNBV files (not edited)
│   └── processed/      # clean tables used by Tableau and the AI layer
├── notebooks/          # exploration
├── sql/                # KPI queries (SQLite / DuckDB)
├── src/                # extract, transform, commentary scripts
├── reports/            # AI-generated executive summaries
├── dashboard/          # Tableau workbook + screenshots
├── requirements.txt
└── README.md
Tech stack

Python (pandas) · SQL (DuckDB) · Tableau Public · Claude API (Anthropic) · Git/GitHub

Data source

Comisión Nacional Bancaria y de Valores (CNBV) — Portafolio de Información, Banca Múltiple: financial indicators and loan portfolio statistics by institution. All data in this project is public. Figures are subject to revision by the regulator.

Status

🚧 Work in progress — see the roadmap below.

[ ] Data extraction
[ ] Cleaning and KPI table
[ ] Tableau Public dashboard
[ ] AI executive commentary
[ ] Final write-up and LinkedIn post
Author

Abraham Apolinar López — Data / BI Analyst, Mexico City.
