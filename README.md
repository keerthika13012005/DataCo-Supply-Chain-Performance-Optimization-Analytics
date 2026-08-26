Here is the complete, cohesive, and ready-to-copy `README.md` content including the formatted table, major insights, security details, and project file structure.

```markdown
<div align="center">

# 📦 DataCo Supply Chain Performance & Optimization Analytics

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![DuckDB](https://img.shields.io/badge/Database-DuckDB-FFF000?style=for-the-badge&logo=duckdb&logoColor=black)](https://duckdb.org/)
[![Streamlit](https://img.shields.io/badge/Dashboard-Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://streamlit.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

*An end-to-end data engineering and operations analytics solution assessing logistics efficiency, fulfillment lead-time variances, and late delivery risks across **180,519 real-world order records**.*

---

</div>

## 📌 Table of Contents
- [🔍 Project Overview](#-project-overview)
- [🎯 Business Problem & Core Objectives](#-business-problem--core-objectives)
- [🛠 Tech Stack & Architecture](#-tech-stack--architecture)
- [📈 Key Findings & Logistics Insights](#-key-findings--logistics-insights)
- [🔐 Data Privacy & Engineering Standards](#-data-privacy--engineering-standards)
- [📁 Repository Structure](#-repository-structure)
- [🚀 Quickstart & Setup Guide](#-quickstart--setup-guide)
- [📊 Dashboard & Workflow Overview](#-dashboard--workflow-overview)

---

## 🔍 Project Overview

Unlike standard customer-facing retail analyses, **DataCo Supply Chain Analytics** dives deep into backend operational mechanics, lead-time variances, and supply chain bottlenecks[cite: 1]. Utilizing a dataset of 180,519 order transactions spanning 5 fulfillment markets and 44 cleaned operational metrics, this project addresses delivery reliability, shipping tier optimization, and inventory reorder signals[cite: 1].

### 💡 Highlights:
* **Dataset**: [DataCo Smart Supply Chain Dataset](https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis) (Kaggle)[cite: 1]
* **Volume**: 180,519 total transactions across global fulfillment routes[cite: 1]
* **Focus Areas**: Scheduled vs. Actual Shipping Days, Delay Days, Shipping Tier Late Risks, PII Data Masking[cite: 1]

---

## 🎯 Business Problem & Core Objectives

Logistics providers frequently suffer from inaccurate delivery promises, resulting in customer dissatisfaction and high operational churn. The primary objectives of this analytical pipeline are:

1. **Evaluate Fulfillment Variance**: Measure disparities between promised delivery dates (`Days for shipping (real)`) and baseline expectations (`Days for shipment (scheduled)`)[cite: 1].
2. **Identify High-Risk Shipping Modes**: Isolate shipping classes with disproportionate late-delivery flags (`Late_delivery_risk`)[cite: 1].
3. **Automate Governance & PII Protection**: Implement automatic data pipeline transformation to scrub personal identifiable information prior to analytics processing[cite: 1].
4. **Deliver Unified Analytics**: Provide an interactive interface backed by a unified SQL query layer for real-time stakeholder decision-making[cite: 1].

---

## 🛠 Tech Stack & Architecture

```text
[ Raw Data (.csv) ] ──> [ db.py (Ingestion & PII Scrubbing) ] ──> [ DuckDB Engine ]
                                                                           │
                                      ┌────────────────────────────────────┴────────────────────────────────────┐
                                      ▼                                                                         ▼
                         [ queries.sql / Notebook ]                                                [ Streamlit App (app.py) ]

```

* **Data Engine**: **DuckDB** – Fast, in-memory analytical SQL processing engine tailored for OLAP queries.


* **Core Language**: **Python 3.x**

* **Data Processing & Visualization**: `pandas`, `matplotlib`, `seaborn`

* **Interactive Web App**: **Streamlit** (`app.py`)


* **SQL Management**: Centralized script execution layer (`queries.sql`) integrated with Python controllers (`db.py`).



---

## 📈 Key Findings & Logistics Insights

Analysis of the 180,519 order records revealed a key operational insight regarding delivery fulfillment across shipping modes:

| Shipping Mode | Total Orders | Late Deliveries | Late Delivery % | Avg Delay (Days) | Risk Level |
| --- | --- | --- | --- | --- | --- |
| **First Class** | 27,814 | 26,513 | **95.3%** | +1.00 | 🔴 Critical |
| **Second Class** | 35,216 | 26,987 | **76.6%** | +1.99 | 🟠 High |
| **Same Day** | 9,737 | 4,454 | **45.7%** | +0.48 | 🟡 Moderate |
| **Standard Class** | 107,752 | 41,023 | **38.1%** | -0.00 | 🟢 Low |

### 🚨 Major Insight: The Premium Shipping Paradox

* **First Class Failure Rate**: First Class shipping accounts for a 95.3% late delivery rate. This failure is caused by overly aggressive target windows set by logistics algorithms rather than actual transit delays.


* **Standard Class Stability**: Standard Class is the most reliable tier, staying on schedule with an average delay variance of 0.00 days.



---

## 🔐 Data Privacy & Engineering Standards

To comply with enterprise data governance standards, the ingestion script (`db.py`) automatically detects and excludes sensitive columns prior to storage in DuckDB:

* 🛡️ **Masked PII**: Customer First/Last Names, Email Addresses, Account Passwords, and Street Addresses.


* ⚙️ **Unified Query Layer**: All queries are maintainable via `queries.sql` to eliminate duplicate logic across notebooks and dashboard controllers.



---

## 📁 Repository Structure

```text
├── 📂 data/               # Raw and processed dataset files (Git ignored)
├── 📜 app.py              # Streamlit dashboard application UI & callbacks
├── 📜 db.py               # DuckDB connection engine & automated PII cleaning pipeline
├── 📜 download_data.py    # Automated dataset fetching utility
├── 📜 queries.sql         # Central SQL repository for analytical metrics
├── 📓 analysis.ipynb      # Interactive Jupyter Notebook for exploratory analysis
├── 📜 requirements.txt    # Python dependencies
└── 📖 README.md           # Project documentation

```

---

## 🚀 Quickstart & Setup Guide

### 1. Clone the Repository

```bash
git clone [https://github.com/](https://github.com/)<your-username>/dataco-supply-chain-analytics.git
cd dataco-supply-chain-analytics

```

### 2. Set Up Virtual Environment

```bash
# macOS/Linux
python3 -m venv venv
source venv/bin/activate

# Windows
python -m venv venv
venv\Scripts\activate

```

### 3. Install Dependencies

```bash
pip install -r requirements.txt

```

### 4. Download Dataset & Ingest Data

```bash
python download_data.py
python db.py

```

### 5. Launch Application or Notebook

* **Run Streamlit Dashboard**:
```bash
streamlit run app.py

```


* **Run Exploratory Notebook**:
```bash
jupyter notebook analysis.ipynb

```



---

## 📊 Dashboard & Workflow Overview

The included **Streamlit application (`app.py`)** provides operational visibility for supply chain management teams:

1. **Fulfillment Overview**: Top-level KPI metrics tracking total volume, overall late delivery rate, and mode distribution.


2. **Shipping Tier Performance**: Comparative drill-down charts identifying lead-time variance across shipping tiers.


3. **Risk Drill-down**: Interactive filtering by region, market, and fulfillment status to identify localized supply chain bottlenecks.



---

*Developed for Supply Chain & Logistics Analytics Optimization*