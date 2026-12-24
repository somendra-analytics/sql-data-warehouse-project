# Naming Conventions

## Overview

This document defines the naming conventions used in the SQL Data Warehouse project to keep database objects, scripts, and documentation consistent and easy to understand.

## 1. General Rules

- Use lowercase letters for database object names.
- Use underscores (`_`) to separate words.
- Use descriptive names that clearly explain the purpose of an object.
- Avoid spaces and special characters in object names.
- Keep naming consistent across all layers.

## 2. Database Schemas

| Layer | Schema | Purpose |
|:---|:---|:---|
| Bronze | bronze | Stores raw data from source systems. |
| Silver | silver | Stores cleaned, standardized, and integrated data. |
| Gold | gold | Stores business-ready data for analytics and reporting. |

## 3. Table Naming

| Layer | Naming Pattern | Example |
|:---|:---|:---|
| Bronze | Source-oriented table names | bronze.crm_cust_info |
| Silver | Source-oriented table names | silver.crm_cust_info |
| Gold dimensions | dim_ prefix | gold.dim_customers |
| Gold facts | fact_ prefix | gold.fact_sales |

## 4. Column Naming

- Use lowercase snake_case.
- Use `_key` for surrogate keys in dimension tables.
- Use `_id` for source-system identifiers.
- Use clear business names for measures and attributes.

Examples:
- customer_key
- customer_id
- order_date
- sales_amount

## 5. Stored Procedures

Use the `load_` prefix for procedures responsible for loading data.

Examples:
- bronze.load_bronze
- silver.load_silver

Use descriptive names for other procedures based on their function.

## 6. SQL Scripts

Organize scripts by data warehouse layer:

- `scripts/bronze/`
- `scripts/silver/`
- `scripts/gold/`

Use descriptive file names that identify the operation and target object.

## 7. Documentation Files

Use lowercase snake_case for documentation file names.

Examples:
- `data_catalog.md`
- `data_architecture.png`
- `data_flow.png`
- `data_integration.png`
- `data_model.png`
- `naming_conventions.md`

---

**Note:** These conventions are a project documentation baseline. Keep them aligned with the actual object and file names used in the repository.
