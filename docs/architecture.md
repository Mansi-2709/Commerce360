# Commerce360 Architecture

## 1. Purpose

Commerce360 is an end-to-end retail customer intelligence platform. It connects multi-source data acquisition, Python ETL, a SQL Server warehouse, business analytics, Power BI, document RAG, an LLM business analyst, and a Streamlit application.

## 2. Logical architecture

```text
DATA SOURCES
  |-- TheLook eCommerce (BigQuery)
  |-- UCI Online Retail II (Excel; independent dataset)
  |-- Public product catalogue (web scraping)
  |-- DummyJSON Products API
  |-- Bain/Flipkart and DHL research PDFs
          |
          v
PYTHON ACQUISITION
  |-- BigQuery extraction
  |-- Excel ingestion
  |-- Web scraping
  |-- API extraction
  |-- PDF text and table extraction
          |
          v
PYTHON ETL / ELT
  |-- Type standardisation
  |-- Cleaning and deduplication
  |-- Data-quality checks
  |-- Run logging and error handling
  |-- SQL Server loading
          |
          v
SQL SERVER DATA WAREHOUSE
  |-- stg: source-shaped staging data
  |-- core: cleaned facts and dimensions
  |-- mart: business-ready views and aggregates
          |
          +--------------------------+
          |                          |
          v                          v
PYTHON ANALYTICS                 POWER BI
  |-- Funnel                     |-- Executive overview
  |-- Revenue and AOV            |-- Conversion funnel
  |-- RFM                        |-- Revenue and AOV
  |-- Cohorts and retention      |-- RFM and retention
  |-- Historical / predictive CLV|-- CLV and market context
  |-- Model validation           |-- SQL-reconciled measures
          |
          v
AI KNOWLEDGE AND ANALYSIS
  |-- PDF parsing and chunking
  |-- Embeddings and vector index
  |-- Retrieval with source/page metadata
  |-- Approved read-only SQL metrics
  |-- Grounded LLM response and evaluation
          |
          v
STREAMLIT APPLICATION
  |-- Business dashboards and analysis
  |-- Customer intelligence
  |-- Research assistant
  |-- AI business analyst
  |-- Report generation
```

## 3. Data-source boundaries

TheLook eCommerce is the primary integrated source for customer journey and transaction analytics. UCI Online Retail II is an independent retailer dataset and will be analysed separately. No customer or product identity will be assumed across these datasets.

Catalogue/API records are ingestion examples and external product observations. They are not historical sales records. Research PDFs provide external market context, not measurements of TheLook customers.

## 4. Warehouse layers

### Staging (`stg`)

- Preserve source-shaped records and source identifiers.
- Add ingestion metadata such as source name, batch/run ID, and ingestion timestamp where appropriate.
- Avoid business aggregation in staging.
- Retain raw source files outside the warehouse where practical.

### Core (`core`)

- Standardise data types and business keys.
- Apply documented cleaning and deduplication rules.
- Model facts and dimensions with explicit grain and relationships.
- Preserve source lineage and relevant source identifiers.

### Marts (`mart`)

- Expose stable, documented business views and aggregates.
- Implement agreed metric definitions.
- Keep output grain explicit.
- Supply Power BI and approved AI metric functions.

## 5. Initial fact and dimension design

Candidate fact tables:

| Table | Intended grain |
|---|---|
| `fact_events` | One row per source event |
| `fact_orders` | One row per order |
| `fact_order_items` | One row per order line |

Candidate dimensions:

- `dim_customer`
- `dim_product`
- `dim_date`
- `dim_session` (subject to source schema and session definition)

These are conceptual starting points, not a final physical schema. We will inspect the real source schema and key relationships before writing DDL.

### Join and aggregation safety

Event, order, and order-item facts have different grains. Joining them directly can multiply rows and inflate counts or revenue. Aggregate each fact to the required common grain before combining measures, or use conformed dimensions and carefully designed views. Validate row counts, distinct keys, and totals after each transformation.

## 6. Data pipeline design

Planned Python modules:

- `extract_bigquery.py`
- `scrape_catalog.py`
- `extract_api.py`
- `ingest_excel.py`
- `extract_pdf_text.py`
- `extract_pdf_tables.py`
- `transform.py`
- `validate.py`
- `load_sqlserver.py`
- `pipeline.py`

The pipeline will be modular, repeatable, and observable. It should record run IDs, source, start/end time, row counts, status, and errors. Raw inputs should remain immutable; transformations should be reproducible.

## 7. Analytics and validation

Business analyses will be developed from agreed SQL marts and independently checked in Python where appropriate. Key outputs include conversion funnel, revenue/AOV, product performance, RFM, cohorts, retention, historical customer value, and predictive CLV.

Predictive CLV will use time-based training and future holdout windows. BG/NBD and Gamma-Gamma will only be used if their assumptions are reasonably supported by the data. Predictions will be compared with a baseline and reported as estimates, not observed facts.

## 8. Power BI

Power BI will connect to SQL Server analytical views. Planned report pages:

1. Executive overview
2. Conversion funnel
3. Revenue and AOV
4. RFM segmentation
5. Cohort and retention
6. CLV
7. Product and market intelligence

DAX measures and dashboard totals will be reconciled against SQL outputs before publication.

## 9. RAG and LLM design

The document pipeline will extract text and tables from approved research PDFs, split content into traceable chunks, attach document/page metadata, generate embeddings, and index the chunks using FAISS or Chroma.

Retrieval will be evaluated using a curated question set. Responses must cite the retrieved document and page. A hybrid assistant will combine:
- Structured, validated metrics from approved read-only SQL views/functions.
- Unstructured external context from retrieved research passages.

The LLM will not have unrestricted database write access. It must distinguish internal dataset results from external benchmarks and disclose when evidence is unavailable.

## 10. Security, reproducibility, and deployment

- Store secrets in environment variables or a secrets manager; never commit them.
- Use least-privilege, read-only database credentials for AI query paths.
- Keep source lineage and transformation rules documented.
- Do not publish private or licensed source data without permission.
- A cloud-hosted Streamlit application cannot automatically access a developer's local SQL Server; deployment will require an appropriately secured hosted data source or sanitised analytical extracts.
- Public Power BI sharing must be reviewed carefully to avoid exposing sensitive data.

## 11. Current implementation status

The repository currently establishes the project documentation and folder structure. No source data has yet been profiled in this repository, and no business results are claimed. Physical schemas, exact source columns, extraction parameters, and metric eligibility rules will be finalised after source inspection.
