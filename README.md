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

Unlike standard customer-facing retail analyses, **DataCo Supply Chain Analytics** dives deep into backend operational mechanics, lead-time variances, and supply chain bottlenecks. Utilizing a dataset of 180,519 order transactions spanning 5 fulfillment markets and 44 cleaned operational metrics, this project addresses delivery reliability, shipping tier optimization, and inventory reorder signals.

### 💡 Highlights:
* **Dataset**: [DataCo Smart Supply Chain Dataset](https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis) (Kaggle)
* **Volume**: 180,519 total transactions across global fulfillment routes
* **Focus Areas**: Scheduled vs. Actual Shipping Days, Delay Days, Shipping Tier Late Risks, PII Data Masking

---

## 🎯 Business Problem & Core Objectives

Logistics providers frequently suffer from inaccurate delivery promises, resulting in customer dissatisfaction and high operational churn. The primary objectives of this analytical pipeline are:

1. **Evaluate Fulfillment Variance**: Measure disparities between promised delivery dates (`Days for shipping (real)`) and baseline expectations (`Days for shipment (scheduled)`).
2. **Identify High-Risk Shipping Modes**: Isolate shipping classes with disproportionate late-delivery flags (`Late_delivery_risk`).
3. **Automate Governance & PII Protection**: Implement automatic data pipeline transformation to scrub personal identifiable information prior to analytics processing.
4. **Deliver Unified Analytics**: Provide an interactive interface backed by a unified SQL query layer for real-time stakeholder decision-making.

---

## 🛠 Tech Stack & Architecture

```text
[ Raw Data (.csv) ] ──> [ db.py (Ingestion & PII Scrubbing) ] ──> [ DuckDB Engine ]
                                                                           │
                                      ┌────────────────────────────────────┴────────────────────────────────────┐
                                      ▼                                                                         ▼
                         [ queries.sql / Notebook ]                                                [ Streamlit App (app.py) ]


