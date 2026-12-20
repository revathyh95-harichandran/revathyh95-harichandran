# Hi, I'm Revathy 👋

**Werkstudent / Working Student – Data Engineering, BI & AI Automation.** I build pipelines that
check their own data, the Power BI reports people open every morning, and the automations that
keep both running.

- 💼 2 years as a data engineer and analyst: Snowflake, SQL, Python, Airflow, Power BI
- 🤖 AI & workflow automation: n8n, LangGraph, LLMs, FastAPI, REST APIs
- 🎓 M.Sc. Project Management & Data Science at **HTW Berlin** (2026 – 2028), 12+ months left
- 🔎 Open to **Werkstudent** roles in data engineering, analytics engineering, BI or workflow automation:
  20 h/week, up to 40 h in semester breaks, my student visa/permit allows Werkstudent work
- 📍 Berlin, Germany · open to on-site, hybrid and remote roles in Germany
  

[![LinkedIn](https://img.shields.io/badge/LinkedIn-revathy--harichandran-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/revathy-harichandran)
[![Email](https://img.shields.io/badge/Email-revathyh95%40gmail.com-D14836?logo=gmail&logoColor=white)](mailto:revathyh95@gmail.com)

---

## What I've built

| Project | What it answers | Stack | Result |
|---|---|---|---|
| [**EU E-Commerce Margin Leakage Warehouse**](https://github.com/revathyh95-harichandran/eu-ecommerce-margin-leakage-warehouse) | Where does an online marketplace lose its margin? | dlt · DuckDB · dbt · Power BI · Terraform | Late-parcel refunds (€124k) cut net margin from 5.1 % to 0.4 % (synthetic data) |
| [**EU Renewables CAPEX Benchmark Warehouse**](https://github.com/revathyh95-harichandran/eu-renewables-capex-benchmark-warehouse) | Is this solar, wind or battery quote fair against the market? | dlt · DuckDB · dbt · Power BI | Overprice flag caught 19 of 20 planted quotes, 0 false alarms (synthetic quotes, public market data) |
| [**Berlin EV Charging Coverage Gap Mart**](https://github.com/revathyh95-harichandran/berlin-ev-charging-coverage-gap-mart) | Which Berlin areas are short of public EV chargers? | dlt · geopandas · DuckDB spatial · dbt · Power BI · Excel VBA | 28 of 542 planning areas have no public charger; backtest on 5,866 new charge points (public data) |
| [**Home-Energy Ticket Agent**](https://github.com/revathyh95-harichandran/de-home-energy-ticket-autoresolve-agent) | Which support tickets can be answered from account data, and which need a person? | LangGraph · Gemini API · FastAPI · DuckDB · dbt | Right action and team on lookup tickets: 75 % vs 23 % for keyword rules; 0 unsafe replies (synthetic data) |
| [**Patient Message Sorter**](https://github.com/revathyh95-harichandran/berlin-practice-inbox-triage-workflow) | Which patient messages need a person right now? | n8n · FastAPI · Ollama · Docker · dbt | Local model: macro-F1 0.87 vs 0.77 for keyword rules; 30 of 30 urgent cases caught; 0 personal data leaked |
| [**Support Request SLA Tracker**](https://github.com/revathyh95-harichandran/support-request-sla-tracker) | Who owns each support request, and when does a promise break? | Power Automate · Power Apps · SharePoint · Power BI | Email to ticket in 22 s; weekly Excel status 11 steps → 0 (synthetic data) |
| [**Berlin Transit SLA Reliability Engine**](https://github.com/revathyh95-harichandran/berlin-transit-sla-reliability-engine) | Which Berlin lines, districts and hours miss the 5-minute promise? | dlt · Snowflake · dbt · DuckDB · Airflow · Power BI | 128,242 departures; buses cause 71 % of late departures |
| [**CreditBridge**](https://github.com/revathyh95-harichandran/creditbridge-ai) | Should a lender approve this loan? | DuckDB · SQL · scikit-learn · Power BI · Streamlit | Decision rule 15 % cheaper than approving everyone |
| [**Credit Card Fraud Detection**](https://github.com/revathyh95-harichandran/credit-card-fraud-detection) | Which payments should the fraud team check first? | pandas · XGBoost · SHAP | Top 50 alerts: 49 real frauds, 1 false alarm |
| [**SECOM Wafer Fault Prediction**](https://github.com/revathyh95-harichandran/secom-case-study) | Which wafers will fail final test? (HTW team case study) | scikit-learn · Boruta · imbalanced-learn | 590 sensors → 18, model picked by cost |

## Tools I use every day

![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?logo=snowflake&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?logo=postgresql&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-FF694B?logo=dbt&logoColor=white)
![Apache Airflow](https://img.shields.io/badge/Airflow-017CEE?logo=apacheairflow&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?logo=n8n&logoColor=white)
![Power Automate](https://img.shields.io/badge/Power%20Automate-0066FF?logo=powerautomate&logoColor=white)
![Power Apps](https://img.shields.io/badge/Power%20Apps-742774?logo=powerapps&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?logo=duckdb&logoColor=black)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?logo=powerbi&logoColor=black)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)

## How I work

- **Tests before trust.** If a dbt test fails, the report doesn't refresh.
- **Plain-English READMEs.** Every project explains its terms with an everyday example.
- **Prototype fast, then harden.** A working end-to-end version first, built fast with AI coding
  tools. Then tests, docs and CI before anyone relies on it.
- **Privacy by default.** Hashed IDs, masking policies and EU-only storage where it matters.

📍 Berlin · 🗣 English (C1), German (A2, improving)
