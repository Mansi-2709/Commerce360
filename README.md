# Commerce360 — Customer Conversion, Retention & Lifetime Value Intelligence Platform

Commerce360 is an end-to-end retail analytics and customer intelligence project. It combines data engineering, business analytics, predictive modelling, business intelligence, and a grounded generative-AI extension.

## Business problem

Help an online fashion and lifestyle retailer understand customer journeys, improve conversion, analyse revenue and average order value (AOV), segment customers, measure retention, and estimate customer lifetime value (CLV).

## Objectives

1. Customer conversion-funnel analytics.
2. Revenue, AOV, basket-size, and product-performance analysis.
3. Explainable RFM customer segmentation.
4. Repeat-purchase and cohort-retention analysis.
5. Historical CLV and predictive CLV validated against a future holdout period.
6. SQL Server warehouse with staging, core, and analytical mart layers.
7. Reproducible Python ingestion, transformation, and validation pipelines.
8. Power BI dashboards backed by validated SQL views.
9. Document ingestion and RAG knowledge base from industry research.
10. Controlled, read-only LLM-powered business analyst.
11. Streamlit application and deployment documentation.

## Technology stack

- Python, Pandas, NumPy, SQLAlchemy, Requests, BeautifulSoup, Playwright
- PyMuPDF, pdfplumber, OpenPyXL
- SQL Server and T-SQL
- scikit-learn; BG/NBD and Gamma-Gamma where assumptions are appropriate
- Power BI and DAX
- Sentence Transformers, FAISS or Chroma, and an LLM API
- Streamlit

Technology choices will be confirmed as each phase begins. Tools will not be added without a clear project need.

## Data sources and boundaries

| Source | Planned use | Boundary |
|---|---|---|
| TheLook eCommerce (BigQuery) | Primary integrated source for users, events, orders, order items, and products | Generated sample data, not actual production retailer data |
| UCI Online Retail II | Independent Excel transaction-analysis exercise | Separate retailer and customer population; never join its customer IDs to TheLook |
| Public product catalogue / practice website | Scraping and ingestion demonstration | Catalogue observations are not historical transactions |
| DummyJSON Products API | API ingestion demonstration | No transaction/customer linkage without a valid mapping |
| Bain/Flipkart and DHL reports | External market context and RAG | Cite document/page; preserve geography, period, and units; not TheLook measurements |

Raw source data will be kept separate and source lineage will be recorded. Dataset licensing, access terms, and redistribution restrictions must be reviewed before publishing data or documents.

## High-level architecture

```text
Data sources -> Python acquisition -> ETL / validation -> SQL Server
                                                   |              |
                                                   v              v
                                            Python analytics   Power BI
                                                   |
                                      Validated business metrics
                                                   |
                                  +----------------+----------------+
                                  |                                 |
                             PDF RAG corpus                   Read-only SQL views
                                  |                                 |
                                  +---------------+-----------------+
                                                  v
                                         LLM Business Analyst
                                                  v
                                            Streamlit app
```

SQL Server is the central analytical store. Structured metrics come from validated SQL views or approved metric functions. RAG retrieves external research with document/page metadata. The LLM explains evidence; it must not invent or silently recalculate metrics.

## Repository structure

```text
Commerce360/
├── data/
│   ├── raw/
│   │   ├── thelook/
│   │   ├── online_retail/
│   │   ├── scraped_catalog/
│   │   ├── api/
│   │   └── pdfs/
│   ├── processed/
│   └── reference/
├── src/
│   ├── extraction/
│   ├── scraping/
│   ├── ingestion/
│   ├── transformation/
│   ├── validation/
│   ├── sql_loader/
│   └── analytics/
├── sql/
│   ├── ddl/
│   ├── staging/
│   ├── core/
│   ├── marts/
│   └── validation/
├── notebooks/
│   ├── 01_data_audit/
│   ├── 02_eda/
│   ├── 03_conversion_funnel/
│   ├── 04_aov_revenue/
│   ├── 05_rfm_segmentation/
│   └── 06_cohort_clv/
├── rag/
│   ├── document_processing/
│   ├── embeddings/
│   ├── retrieval/
│   ├── evaluation/
│   └── reporting/
├── app/
│   └── streamlit/
├── powerbi/
├── docs/
├── tests/
├── requirements.txt
└── README.md
```

## Execution roadmap

| Phase | Scope | Status |
|---|---|---|
| 0 | Business understanding, KPI definitions, repository setup | In progress |
| 1 | Data-source access, inspection, acquisition | Not started |
| 2 | Python extraction, ETL, validation, SQL loading | Not started |
| 3 | SQL Server warehouse | Not started |
| 4 | Funnel, revenue, RFM, cohort, retention, CLV analytics | Not started |
| 5 | Power BI dashboards and SQL reconciliation | Not started |
| 6 | LLM fundamentals, RAG, hybrid assistant, evaluation | Not started |
| 7 | Streamlit integration and deployment | Not started |
| 8 | Portfolio documentation and presentation | Not started |

## Analytical principles

- Define the grain of every fact table and analytical output.
- Prevent join fan-out when combining event-, order-, and order-item-level data.
- Reconcile dashboard and model metrics to SQL.
- Preserve raw inputs, source lineage, and pipeline run information.
- Distinguish observed, estimated, simulated, and externally sourced information.
- Validate predictive CLV on a time-based future holdout and compare with a baseline.
- Use controlled, read-only SQL access for AI-generated analysis.
- Ground RAG responses in retrieved passages and provide document/page citations.
- Never commit credentials, API keys, private data, or copyrighted source files without permission.

## Getting started

This repository contains the project foundation and documentation. Implementation will proceed phase by phase.

1. Review `docs/metric_definitions.md`.
2. Review `docs/architecture.md`.
3. Review `docs/source_register.csv`.
4. Begin Phase 1 by accessing and profiling the TheLook eCommerce BigQuery dataset.

No analytical results are claimed at repository setup stage. Findings will be added only after source data has been extracted, validated, and analysed.

**Current phase:** Phase 0 — Business understanding and project setup.
