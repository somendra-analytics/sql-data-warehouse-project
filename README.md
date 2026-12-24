# 🏗️ SQL Data Warehouse Project



📌 Project Overview

This project demonstrates the development of a modern **SQL Server Data Warehouse** using the **Medallion Architecture (Bronze, Silver, and Gold layers)**.

The objective is to consolidate sales data from two source systems — **ERP and CRM** — into a centralized data warehouse, perform data cleansing and transformation, and prepare business-ready datasets for analytical reporting and informed decision-making.

 🎯 Project Objectives

- Build a modern Data Warehouse using SQL Server.
- Import data from ERP and CRM source systems.
- Clean and resolve data quality issues.
- Integrate data from multiple source systems.
- Create business-ready data models.
- Support analytical queries and reporting.

---

 🏛️ Data Architecture

The data architecture follows the Medallion Architecture, consisting of three layers:

 🔄 Overall Data Flow
 📁 Source Systems (ERP & CRM)

⬇️

🥉 Bronze Layer — Raw Data

⬇️

🥈 Silver Layer — Cleaned & Standardized Data

⬇️

🥇 Gold Layer — Business-Ready Data

⬇️

📊 BI & Reporting | Ad-Hoc SQL Queries | Machine Learning

 🥉 1. Bronze Layer — Raw Data

The Bronze Layer stores raw data as-is from the source systems.

| Attribute       | Description                  |
| --------------- | ---------------------------- |
| Source          | ERP and CRM CSV Files        |
| Object Type     | Tables                       |
| Interface       | Files in Folders             |
| Loading         | Batch Processing             |
| Loading Method  | Full Load, Truncate & Insert |
| Transformations | No Transformations           |
| Data Model      | None (As-Is)                 |

**Purpose:** Preserve the original source data before applying transformations.

### 🥈 2. Silver Layer — Cleaned & Standardized Data

The Silver Layer includes data cleansing, standardization, and normalization processes to prepare data for analysis.

| Attribute            | Description                  |
| -------------------- | ---------------------------- |
| Object Type          | Tables                       |
| Loading              | Batch Processing             |
| Loading Method       | Full Load, Truncate & Insert |
| Data Cleansing       | Yes                          |
| Data Standardization | Yes                          |
| Data Normalization   | Yes                          |
| Derived Columns      | Yes                          |
| Data Enrichment      | Yes                          |
| Data Model           | None (As-Is)                 |

**Purpose:** Improve data quality, consistency, and reliability.

### 🥇 3. Gold Layer — Business-Ready Data

The Gold Layer contains business-ready data modeled for reporting and analytics.

| Attribute         | Description                  |
| ----------------- | ---------------------------- |
| Object Type       | Views                        |
| Loading           | No Separate Data Load        |
| Data Integration  | Yes                          |
| Aggregations      | Yes                          |
| Business Logic    | Yes                          |
| Data Models       | Star Schema                  |
| Additional Models | Flat Table, Aggregated Table |

**Purpose:** Provide structured, business-ready data for analytical queries and reporting.

---

## 📁 Repository Structure

The repository is organized into the following folders and files:

📂 **sql-data-warehouse-project**

- 📂 **datasets/**

  - Raw datasets used in the project (ERP and CRM CSV files).

- 📂 **docs/**

  - 📄 etl.drawio — ETL techniques and methods.
  - 📄 data_architecture.drawio — Project data architecture.
  - 📄 data_catalog.md — Dataset and field descriptions.
  - 📄 data_flow\.drawio — Data flow diagram.
  - 📄 data_models.drawio — Data models and Star Schema.
  - 📄 naming-conventions.md — Naming guidelines for tables, columns, and files.

- 📂 **scripts/**

  - 📂 bronze/ — Scripts for raw data extraction and loading.
  - 📂 silver/ — Scripts for data cleaning and transformation.
  - 📂 gold/ — Scripts for analytical data models.

- 📂 **tests/**

  - Data testing and quality validation resources.

- 📄 **README.md** — Project overview and instructions.

- 📄 **LICENSE** — License information.

- 📄 **.gitignore** — Files and directories ignored by Git.

- 📄 **requirements.txt** — Project dependencies and requirements.

---

## 🛠️ Technologies & Tools

| Tool                                   | Purpose                                             |
| -------------------------------------- | --------------------------------------------------- |
| 🗄️ SQL Server Express                 | Lightweight database server                         |
| 💻 SQL Server Management Studio (SSMS) | Database management and SQL development             |
| 🔤 SQL                                 | Data loading, cleaning, and transformation          |
| 🐙 Git & GitHub                        | Version control and project hosting                 |
| 🎨 Draw\.io                            | Architecture, data flow, and data modeling diagrams |
| 📝 Notion                              | Project planning and organization                   |

---

## 🔗 Important Links & Tools

All tools and resources used in this project are free to access.

| Resource                                   | Description                                                | Access                                                                                          |
| ------------------------------------------ | ---------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| 📂 **Datasets**                            | Access the project datasets (ERP and CRM CSV files).       | [View Datasets](https://github.com/DataWithBaraa/sql-data-warehouse-project/tree/main/datasets) |
| 🗄️ **SQL Server Express**                 | Lightweight server for hosting the SQL database.           | [Download SQL Server](https://www.microsoft.com/en-us/sql-server/sql-server-downloads)          |
| 💻 **SQL Server Management Studio (SSMS)** | GUI for managing and interacting with databases.           | [Download SSMS](https://learn.microsoft.com/en-us/ssms/install/install)                         |
| 🐙 **Git Repository**                      | Manage, version, and collaborate on project code.          | [GitHub](https://github.com/)                                                                   |
| 🎨 **Draw\.io**                            | Design data architecture, models, flows, and diagrams.     | [Open Draw.io](https://app.diagrams.net/)                                                       |
| 📝 **Notion**                              | All-in-one tool for project management and organization.   | [Open Notion](https://www.notion.so/)                                                           |
| 📚 **Notion Project Steps**                | Reference for all project phases and implementation tasks. | Course-provided Notion project resource                                                         |

---

## 🚀 Project Requirements

### Building the Data Warehouse (Data Engineering)

**Objective**

Develop a modern data warehouse using SQL Server to consolidate sales data, enabling analytical reporting and informed decision-making.

### Specifications

| Requirement       | Description                                                                                   |
| ----------------- | --------------------------------------------------------------------------------------------- |
| **Data Sources**  | Import data from two source systems (ERP and CRM) provided as CSV files.                      |
| **Data Quality**  | Cleanse and resolve data quality issues prior to analysis.                                    |
| **Integration**   | Combine both sources into a single, user-friendly data model designed for analytical queries. |
| **Scope**         | Focus on the latest dataset; historical data is not required.                                 |
| **Documentation** | Provide clear documentation of the data architecture, data models, and project details.       |

---

## 📦 Project Deliverables

- [x] Database and schema creation.
- [x] Bronze Layer — Raw Data Ingestion.
- [x] Silver Layer — Data Cleansing and Transformation.
- [x] Gold Layer — Business-Ready Data.
- [x] Data Modeling.
- [x] Data Catalog.
- [x] Project Documentation.

---

## 🧠 Key Concepts Demonstrated

- Data Warehouse Architecture
- Medallion Architecture
- ETL (Extract, Transform, Load)
- Data Integration
- Data Cleansing and Standardization
- SQL Server Stored Procedures
- Data Modeling
- Star Schema
- Fact and Dimension Tables
- Analytical SQL Queries
- Data Documentation

---

## ✅ Project Status

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/STATUS-COMPLETED-brightgreen?style=for-the-badge](https://img.shields.io/badge/STATUS-COMPLETED-brightgreen?style=for-the-badge)" alt="Project Completed"/>
\</p>

The SQL Data Warehouse project has been successfully completed, covering all three layers of the Medallion Architecture — Bronze, Silver, and Gold — along with data modeling and project documentation.

---

## 📜 License

This project is licensed under the **MIT License**.

The MIT License is a permissive open-source license that allows users to use, copy, modify, merge, publish, distribute, sublicense, and sell copies of the software.

### Permissions

- ✅ Commercial Use
- ✅ Modification
- ✅ Distribution
- ✅ Private Use

### Limitations

- ❌ Liability
- ❌ Warranty

### Conditions

- The original copyright notice must be included.
- The MIT License text must be included with copies or substantial portions of the project.

For complete license terms, see the [**LICENSE**](LICENSE) file in this repository.

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/Open%20Source-MIT%20License-green?style=for-the-badge&logo=opensourceinitiative&logoColor=white](https://img.shields.io/badge/Open%20Source-MIT%20License-green?style=for-the-badge\&logo=opensourceinitiative\&logoColor=white)" alt="MIT License"/>
\</p>

---

## 👨‍💻 About the Author

**Somendra Mani Tripathi**

*Aspiring Business Analyst | SQL | Data Analytics*

I am a B.Com student interested in Business Analysis, Data Analytics, and Business Intelligence. I am building practical skills through hands-on projects involving SQL, data management, and analytical problem-solving.

\<p align="center">   \<a href="[https://github.com/somendra-analytics](https://github.com/somendra-analytics)">     \<img src="[https://img.shields.io/badge/GitHub-somendra--analytics-181717?style=for-the-badge&logo=github](https://img.shields.io/badge/GitHub-somendra--analytics-181717?style=for-the-badge\&logo=github)" alt="GitHub"/>   \</a>   \<a href="[https://www.linkedin.com/in/somendra-mani-tripathi-0a1a9639a/](https://www.linkedin.com/in/somendra-mani-tripathi-0a1a9639a/)">     \<img src="[https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge\&logo=linkedin)" alt="LinkedIn"/>   \</a> \</p>

---

\<p align="center">
&#x20; \<strong>Built with SQL Server | Data Engineering | Analytics\</strong>
\</p>

\<p align="center">
&#x20; ⭐ If you find this project useful, consider giving it a star!
\</p>
