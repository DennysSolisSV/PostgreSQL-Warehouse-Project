# Data Warehouse and Analytics Project

Welcome to the **Data Warehouse and Analytics Project** repository! This project demonstrates a comprehensive data warehousing and analytics solution—from building a modern data warehouse in **PostgreSQL** to generating actionable business insights. Designed as a portfolio project, it highlights industry best practices in data engineering and analytics.

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)

---

## 🏗️ Data Architecture

The data architecture follows the **Medallion Architecture** (`Bronze` → `Silver` → `Gold`) layers to separate raw ingestion, data cleansing, and business-ready modeling:

```text
  Source Systems (CSV)
   ├── ERP System
   └── CRM System
           │
           ▼
┌─────────────────────┐      ┌─────────────────────┐      ┌─────────────────────┐
│    Bronze Layer     │ ───▶ │    Silver Layer     │ ───▶ │     Gold Layer      │
│   Raw Data Load     │      │ Cleanse & Standard. │      │   Star Schema / BI  │
└─────────────────────┘      └─────────────────────┘      └─────────────────────┘

