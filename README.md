# IAM Analytics | Access Governance Dashboard

A Python and Dash portfolio prototype for visualizing identity and access management data.

## Project structure

| File | Purpose |
|---|---|
| `dashboard.py` | Dashboard prototype |
| `Iam-data.csv` | Example input dataset |

## Architecture

```mermaid
flowchart LR
 C[Example CSV] --> P[Pandas]
 P --> V[Plotly charts]
 V --> D[Dash interface]
```

## Local setup

```bash
git clone https://github.com/rishi9cyber/IAM-Business-Analysis-dashboard.git
cd IAM-Business-Analysis-dashboard
python -m venv .venv
```

Activate the virtual environment, then install the prototype dependencies:

```bash
python -m pip install "dash<3" pandas plotly
```

Review the CSV path in the script and ensure its capitalization matches `Iam-data.csv`, especially on case-sensitive systems. Run `python dashboard.py` locally and open the address printed in the terminal. These setup steps have not been runtime-tested.

## Governance analytics roadmap

- Distinct identity and role counts
- Entitlement overlap and role consolidation candidates
- Organizational hierarchy drill-down
- Access review exceptions and risk-based reporting

These are proposed enhancements, not existing dashboard features.

## Data protection

Use synthetic or explicitly authorized, anonymized data. Do not publish employee records, production entitlements or internal system identifiers.

## Scope

Educational prototype; not a compliance certification or production reporting system.
