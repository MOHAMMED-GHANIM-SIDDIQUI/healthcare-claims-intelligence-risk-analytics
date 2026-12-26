<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MOHAMMED-GHANIM-SIDDIQUI/MOHAMMED-GHANIM-SIDDIQUI/main/assets/health-dark.svg"><img src="https://raw.githubusercontent.com/MOHAMMED-GHANIM-SIDDIQUI/MOHAMMED-GHANIM-SIDDIQUI/main/assets/health-light.svg" width="100%" alt="Healthcare Claims. Cost, risk and anomaly analysis on synthetic data."></picture>

# Healthcare Claims Analytics

A healthcare analytics project on insurance claims. It generates synthetic Medicare-style claims, calculates cost and utilisation measures, scores members and providers, and publishes the results as an interactive dashboard.

**[Open the dashboard](https://mohammed-ghanim-siddiqui.github.io/healthcare-claims-intelligence-risk-analytics/)**

All the default records are synthetic. They are not real patient, provider or payer data. If you use your own data, do not add patient details or confidential information to a public repository.

## What it covers

- Cost per member per month by state and plan type
- High-cost members and chronic conditions
- 30-day readmissions
- Provider comparison by cost, utilisation and quality
- Claims flagged for review because of unusual patterns
- Two models, for high-cost risk and readmission risk

## How it works

```mermaid
flowchart LR
    User["Analyst"] --> CLI["Pipeline CLI"]
    CLI --> Source{"Data source"}
    Source --> Synthetic["Synthetic claims generator"]
    Source --> Custom["Custom claims CSV"]
    Synthetic --> Tables["Member, provider, claim, episode, risk tables"]
    Custom --> Tables
    Tables --> Warehouse["SQLite warehouse and CSV exports"]
    Tables --> Marts["Claims, PMPM, provider, readmission, FWA, HCC marts"]
    Tables --> Models["High-cost and readmission models"]
    Marts --> Quality["Data-quality checks"]
    Models --> Quality
    Marts --> Dashboard["Interactive dashboard"]
    Models --> Dashboard
    Quality --> Dashboard
    Dashboard --> Pages["GitHub Pages"]
```

## Setup

```bash
git clone https://github.com/MOHAMMED-GHANIM-SIDDIQUI/healthcare-claims-intelligence-risk-analytics.git
cd healthcare-claims-intelligence-risk-analytics
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python scripts/run_healthcare_claims_pipeline.py
python scripts/serve_dashboard.py
```

To change the size of the sample data, use the `--claims`, `--members` and `--seed` options. To load your own file, use `--custom-claims` with the format in `data/raw/custom_claims_template.csv`.

Run the tests with `python -m pytest`. The dashboard is published to GitHub Pages with GitHub Actions.

## Project structure

```text
healthcare-claims-intelligence-risk-analytics/
|
|-- README.md
|-- requirements.txt
|-- pyproject.toml
|
|-- src/
|   |-- claims_intelligence/
|       |-- config.py
|       |-- custom_data.py
|       |-- data_generation.py
|       |-- documentation.py
|       |-- marts.py
|       |-- models.py
|       |-- pipeline.py
|       |-- quality.py
|       |-- reporting.py
|       |-- warehouse.py
|
|-- scripts/
|   |-- run_healthcare_claims_pipeline.py
|   |-- serve_dashboard.py
|   |-- build_static_site.py
|
|-- tests/
|   |-- test_pipeline.py
|
|-- docs/
|   |-- architecture.md
|   |-- custom_data_guide.md
|   |-- dashboard_spec.md
|   |-- data_dictionary.md
|   |-- data_sources.md
|   |-- kpi_dictionary.md
|   |-- model_cards.md
|
|-- data/
|   |-- raw/
|       |-- custom_claims_template.csv
|
|-- .github/
|   |-- workflows/
|       |-- deploy-pages.yml
```

## Tools

Python, pandas, scikit-learn, SQLite, Plotly, pytest, GitHub Actions
