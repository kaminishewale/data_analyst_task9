# Data Analyst Internship - Task 9: SQL Data Modeling (Star Schema)

## 📌 Project Overview
This project involves transforming a flat e-commerce transaction dataset into a structured Star Schema Data Warehouse model. Deconstructing flat data into specialized fact and dimension tables optimizes analytical query efficiency, reduces data redundancy, and establishes an intuitive architecture for Business Intelligence (BI) reporting tools.

## 🌟 Data Model Architecture



* **Fact Table:** `fact_sales` (Stores transactional metrics like Sales, Profit, and Quantity alongside mapped surrogate keys).
* **Dimension Tables:** * `dim_customer` (Customer profile segments)
  * `dim_product` (Product catalogs and hierarchical merchandise categories)
  * `dim_region` (Geographic structural market definitions)

## 📂 Deliverables Included
1. **`task9_window.sql`**: Comprehensive SQL build file containing structural DDL scripts, data pipeline transformations, indexing, and analytics reporting joins.
2. **`star_schema_diagram.png`**: An entity-relationship diagram mapping out foreign key integrity pathways from the dimensions to the central transaction hub.
3. **`analysis_output.csv`**: Aggregated performance report showing localized regional revenue summaries pulled directly from our optimized schema.

## 💡 Key Modeling Principles Applied
* **Surrogate Keys (`INTEGER PRIMARY KEY AUTOINCREMENT`)**: Utilized to insulate internal warehouse keys from changing structural source system product/customer identifiers.
* **Performance Indexing (`CREATE INDEX`)**: Built specific database indices across structural foreign join properties to bypass systemic full-table scans during heavy multi-table operations.
* **Data Integrity Checks**: Verified records map seamlessly via strict relational foreign key conditions.
