# NovaMart DW Analytics Engineering Project

A production-grade ELT analytics engineering capstone project simulating a SaaS subscription business. Demonstrates end-to-end data pipeline from OLTP simulation to a modern dimensional warehouse on Snowflake using dbt Core.

## One-Line Summary
Full ELT pipeline: Simulated OLTP (Postgres + Python generator for 100k+ daily transactions), ingestion to Snowflake RAW, dbt transformations (SCD2 dims, incremental facts, snapshots, 50+ tests), and GitHub Actions CI.

## Main Goals
- Design normalized OLTP schema for SaaS domain (25+ tables: customers, subscriptions, invoices, etc.).
- Simulate realistic data generation (inserts/updates for SCD2 triggers, late-arriving data).
- Build layered warehouse: RAW/STAGING → CORE (dims/facts) → MARTS.
- Advanced dbt features: Incremental models, snapshots, tests, docs.
- CI/CD: GitHub Actions for dbt run/test on push.

## Tech Stack
- OLTP: PostgreSQL (Docker)
- Simulator: Python (Faker)
- Warehouse: Snowflake
- ELT: dbt Core (Snowflake adapter)
- Versioning/CI: Git + GitHub Actions
- Optional: Power BI for BI layer

## Quick Start
1. Set up env: Docker for Postgres, Python venv, dbt-snowflake.
2. Run OLTP simulator: `python simulator.py` (generates CSVs).
3. Ingest to Snowflake: COPY INTO RAW tables.
4. dbt commands:
   - `dbt deps` (install packages)
   - `dbt seed` (for lookups like dim_date)
   - `dbt run --target dev` (build models)
   - `dbt test` (run 50+ tests)
   - `dbt docs generate && dbt docs serve` (view docs/lineage)

## Resources
- Learn more about dbt [in the docs](https://docs.getdbt.com/docs/introduction)
- Check out [Discourse](https://discourse.getdbt.com/) for commonly asked questions and answers
- Join the [chat](https://community.getdbt.com/) on Slack for live discussions and support

This project aligns with resume entry: Designed end-to-end ELT for 100k+ daily transactions, SCD2 dims, incremental facts over 3 years, 50+ dbt tests with CI/CD.