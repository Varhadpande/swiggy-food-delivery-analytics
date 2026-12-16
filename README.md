# Swiggy Food Delivery Analytics Platform (Snowflake)

An end-to-end **Snowflake ELT platform** for a food-delivery business. CSV extracts for customers, addresses, restaurants, menus, orders, order items and deliveries are loaded through a three-layer design (stage, clean, consumption). The platform uses Streams for incremental loads, SCD Type 2 dimensions, an order-item fact table, revenue KPI views and a **Streamlit in Snowflake** dashboard.

---

## Table of Contents
1. [Project Overview](#project-overview)
2. [Architecture](#architecture)
3. [Tech Stack](#tech-stack)
4. [Repository Structure](#repository-structure)
5. [Layers and Ingestion Pattern](#layers-and-ingestion-pattern)
6. [Entities](#entities)
7. [Data Model](#data-model)
8. [KPI Views](#kpi-views)
9. [Streamlit Dashboard](#streamlit-dashboard)
10. [Governance](#governance)
11. [How to Run](#how-to-run)
12. [Challenges and Lessons](#challenges-and-lessons)
13. [Known Issues and Improvements](#known-issues-and-improvements)

---

## Project Overview
Source files cover customers, customer addresses, restaurants, restaurant locations, menu items, orders, order items, delivery agents and deliveries. The goal is to ingest them reliably, keep file-level lineage, standardize the data, capture incremental changes, keep history in dimensions, build an order-item reporting fact and show revenue KPIs on a dashboard.

## Architecture
CSV files → Internal stage (CSV_STG)
│ COPY INTO (all columns as TEXT + file audit columns)
▼
STAGE_SCH raw tables + append-only Streams
│ MERGE (typed, standardized, TRY_TO_* conversions)
▼
CLEAN_SCH current-state entities + standard Streams
│ MERGE (SCD2)
▼
CONSUMPTION_SCH SCD2 dims, DATE_DIM, ORDER_ITEM_FACT, KPI views
│
▼
Streamlit in Snowflake dashboard


**Principle:** raw data stays reproducible, clean data is typed and standardized, and consumption data is built for analysis.

## Tech Stack
- Snowflake: internal stages, file formats, Streams, `COPY INTO`, `MERGE`, tags and masking policies
- Streamlit in Snowflake (Python 3.11, Altair, Snowpark session)
- Warehouse: `ADHOC_WH` (X-Small, auto-suspend 60 seconds)
- Database: `SANDBOX`

## Repository Structure

**Principle:** raw data stays reproducible, clean data is typed and standardized, and consumption data is built for analysis.

## Tech Stack
- Snowflake: internal stages, file formats, Streams, `COPY INTO`, `MERGE`, tags and masking policies
- Streamlit in Snowflake (Python 3.11, Altair, Snowpark session)
- Warehouse: `ADHOC_WH` (X-Small, auto-suspend 60 seconds)
- Database: `SANDBOX`

## Repository Structure
.
├── create db + schema.sql
├── customer entity.sql
├── customer address entity.sql
├── location entity.sql
├── restaurant entity.sql
├── menu entity.sql
├── delivery agent.sql
├── orders entity.sql
├── order item entity.sql
├── delivery entity.sql
├── date dim.sql
├── order item fact.sql
├── kpi views.sql
├── streamlit_app.py
├── snowflake.yml
├── pyproject.toml
└── README.md


## Layers and Ingestion Pattern

| Schema | Role |
|---|---|
| `STAGE_SCH` | Raw ingestion, file format `CSV_FILE_FORMAT`, stage `CSV_STG` |
| `CLEAN_SCH` | Typed, standardized current-state entities |
| `CONSUMPTION_SCH` | Dimensions, fact, KPI views |
| `COMMON` | Governance tags and masking policies |

Every entity follows this pattern:
1. Create a raw table with business columns as `TEXT`.
2. Add audit columns: `_STG_FILE_NAME`, `_STG_FILE_LOAD_TS`, `_STG_FILE_MD5`, `_COPY_DATA_TS`.
3. Create an append-only Stream on the raw table.
4. Load with `COPY INTO` from a staged `SELECT` (`ON_ERROR = ABORT_STATEMENT`).
5. Create the typed clean table and a standard Stream on it.
6. Merge the raw Stream into the clean table.
7. For master data, merge the clean Stream into an SCD2 dimension.
8. Load delta files and repeat.

## Entities

| Entity | Clean table | Consumption |
|---|---|---|
| Customer | `CLEAN_SCH.CUSTOMER` | `CUSTOMER_DIM` (SCD2) |
| Customer address | `CLEAN_SCH.CUSTOMER_ADDRESS` | `CUSTOMER_ADDRESS_DIM` (SCD2) |
| Location | `CLEAN_SCH.RESTAURANT_LOCATION` (state code, city tier, capital and UT flags) | `RESTAURANT_LOCATION_DIM` (SCD2) |
| Restaurant | `CLEAN_SCH.RESTAURANT` | `RESTAURANT_DIM` (SCD2) |
| Menu | `CLEAN_SCH.MENU` | `MENU_DIM` (SCD2) |
| Delivery agent | `CLEAN_SCH.DELIVERY_AGENT` | `DELIVERY_AGENT_DIM` (SCD2) |
| Orders | `CLEAN_SCH.ORDERS` | Used by the fact |
| Order item | `CLEAN_SCH.ORDER_ITEM` | Fact driver |
| Delivery | `CLEAN_SCH.DELIVERY` | Used by the fact |

SCD2 dimensions use `EFF_START_DATE`, `EFF_END_DATE` and `IS_CURRENT`. A standard Stream shows an update as a DELETE (old) and an INSERT (new) image, which the merge uses to close and create versions.

## Data Model
- **`DATE_DIM`:** one row per day (year, quarter, month, week, day of year, day of week, day name), built with a recursive CTE.
- **`ORDER_ITEM_FACT`:** one row per order item, with quantity, price, subtotal, order and delivery attributes, and dimension keys.

CUSTOMER_DIM RESTAURANT_DIM MENU_DIM DELIVERY_AGENT_DIM LOCATION_DIM DATE_DIM
\ | | | | /
ORDER_ITEM_FACT


## KPI Views
- `VW_YEARLY_REVENUE_KPIS`
- `VW_MONTHLY_REVENUE_KPIS`
- `VW_DAILY_REVENUE_KPIS`
- `VW_DAY_REVENUE_KPIS` (revenue by day name)
- `VW_MONTHLY_REVENUE_BY_RESTAURANT`

The yearly, monthly and daily views count `Delivered` orders only. Metrics include total revenue, distinct orders, average revenue per order, average revenue per item and maximum subtotal.

## Streamlit Dashboard
- Gets a Snowpark session with `get_active_session()`.
- Shows all-years revenue, order count and max value, plus a year selector.
- Shows year-over-year deltas for revenue, orders, average order value, average item value and max value.
- Shows monthly revenue as bar and line charts (Altair), and a top-10 restaurants table.
- Deployed with `snowflake.yml` and `pyproject.toml`.

## Governance
- A `PII_POLICY_TAG` with the values PII, PRICE, SENSITIVE and EMAIL.
- Three masking policies for PII, email and phone.
- Sensitive columns are tagged (customer mobile, email, gender, date of birth, restaurant phone).
- Masking policies still need to be attached to tags or columns to take effect.

## How to Run
1. Run `create db + schema.sql` (warehouse, database, schemas, file format, stage, tags).
2. Upload the initial files to `@STAGE_SCH.CSV_STG/INITIAL/...` and check them with `LIST` and a staged `SELECT`.
3. For each entity, run the raw load, the raw-to-clean merge and the SCD2 merge.
4. Build `DATE_DIM`, then `ORDER_ITEM_FACT`, then the KPI views.
5. Deploy the Streamlit app.
6. For delta files, repeat the loads and merges (use Snowflake Tasks or an external orchestrator).

## Challenges and Lessons
- **Mixed formats:** Keep raw values as text, and use `TRY_TO_*` functions in the clean layer.
- **Streams:** A Stream holds only unconsumed changes, so don't join several Streams as if they were full tables. Drive loads from one Stream and join to current clean tables.
- **SCD2:** Match on `IS_CURRENT = TRUE`, use null-safe comparisons, and hash with separators.
- **Lineage:** Audit columns trace every row to its source file.
- **Fact grain:** `SUM(SUBTOTAL)` is only correct if `SUBTOTAL` is at item level.
- **Cost:** Use an auto-suspending X-Small warehouse for development. In production, separate ingestion, transformation and BI warehouses.

## Known Issues and Improvements

| Area | Issue | Fix |
|---|---|---|
| Customer address | `COPY INTO` column list swaps `STATE` and `PINCODE` | Use `city, state, pincode` in the target list |
| Customer, restaurant | Initial data is loaded into clean directly and then merged again from the same Stream | Use a single path (the raw Stream merge) |
| Customer | Initial insert and merge use different timestamp formats | Standardize the timestamp contract |
| Menu | Raw-to-clean merge reads `STAGE_SCH.MENU` instead of `MENU_STM` | Read from the Stream |
| Location | `CREATE TABLE` fails on rerun. Delhi is changed to New Delhi in the state column. State codes and city tiers are hardcoded | Use `IF NOT EXISTS`, keep state and city separate, and move mappings to reference tables |
| Location dim | The merge matches only on `LOCATION_ID` and `ACTIVE_FLAG` | Compare every tracked attribute and add `CURRENT_FLAG = TRUE` |
| SCD2 (all dims) | Missing `IS_CURRENT = TRUE`, null-safe comparisons and hash separators | Add them |
| Delivery agent | Unqualified `DELIVERY_AGENT_ID` and `LOCATION_ID_FK` in `VALUES`. Implicit text-to-number cast in the `ON` clause | Qualify with `SOURCE.` and cast explicitly |
| Order item, delivery | Merge keys include foreign keys, so corrected rows can become duplicates | Merge on the primary key only |
| Orders | Updates every matched row | Add `IS DISTINCT FROM` checks |
| Order item fact | Joins several Streams. Trailing comma. `QUANTITY::NUMBER(2)`. Unused `PAYMENT_METHOD`. SCD2 dims joined by business key only. Customer-address join can multiply rows | Drive from `ORDER_ITEM_STM` and join to current clean tables, use `NUMBER(10,2)`, fix the syntax, use effective-date lookups, and use the address ID from the order or delivery |
| Date dim | `>` excludes the first order date. Week functions depend on session settings. No future dates | Use `>=`, use ISO functions, extend into the future, and use a `YYYYMMDD` key |
| KPI views | `VW_DAY_REVENUE_KPIS` has no delivered filter. Restaurant view includes status in its grain | Apply one revenue definition and filter or aggregate by restaurant |
| Streamlit | No caching or empty-result handling. Revenue cast to `NUMBER(10)`. Debug prints. Top-restaurant query can repeat restaurants | Use `st.cache_data`, handle empty results, keep decimals, remove prints and filter to delivered |
| Governance | Masking policies are defined but not attached | Attach them to tags and add role-based logic |
| Data quality | `TRY_TO_*` can silently return null | Add a reject table and checks for row counts, duplicate keys and revenue reconciliation |
| Syntax | `//` comments. The delta restaurant file is copied twice | Use `--` comments and one controlled `COPY` per file |

## Interview Summary
> Designed a three-layer Snowflake ELT platform: raw text staging with file audit columns, Streams-driven merges into typed clean entities, SCD2 dimensions, an order-item fact table, revenue KPI views and a Streamlit dashboard, with tag-based data classification and masking policies for sensitive data.
> 
