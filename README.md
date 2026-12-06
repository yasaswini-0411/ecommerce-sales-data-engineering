# 🛒 E-Commerce Sales Data Engineering Pipeline

An end-to-end E-Commerce Sales Data Engineering project built using **Databricks, PySpark, Python, Auto Loader and Medallion Architecture**.

This project demonstrates how raw e-commerce order data can be ingested, cleaned, transformed and organized into analytical datasets to support business reporting and decision-making.

## 🎯 Project Overview

The objective of this project is to build a data engineering pipeline that processes raw e-commerce sales data using Databricks and transforms it into structured datasets for business analysis.

The project follows the **Medallion Architecture (Bronze, Silver and Gold)** to organize data through different stages of processing.

## 🏗️ Architecture

The pipeline follows three main layers:

### 🥉 Bronze Layer – Raw Data Ingestion

- Ingests raw e-commerce order data from CSV files.
- Uses Databricks Auto Loader for incremental file ingestion.
- Captures ingestion timestamps.
- Tracks source file names.
- Stores ingested records in the Bronze table.

**Table:** `bronze_orders_sdp`

### 🥈 Silver Layer – Data Cleaning & Transformation

- Trims and standardizes string columns.
- Standardizes customer names, cities, product names and categories.
- Standardizes payment modes and order statuses.
- Handles blank values.
- Converts order dates into date format.
- Converts quantity and unit price into appropriate data types.
- Calculates order amounts in the typed Silver transformation.

**Tables:**
- `silver_orders_cleaned`
- `silver_orders_typed`

### 🥇 Gold Layer – Business Analytics

The Gold layer contains analytical datasets designed to support business reporting.

The project includes:

| Gold Table | Description |
|---|---|
| `gold_delivered_orders` | Filters delivered orders for analysis |
| `gold_city_sales` | City-wise sales analysis |
| `gold_category_sales` | Category-wise order and sales analysis |
| `gold_product_sales` | Product-wise order and quantity analysis |

These datasets provide a foundation for analyzing e-commerce sales performance.

## 🔄 Pipeline Workflow

1. Raw CSV files are placed in the Databricks landing location.
2. Auto Loader ingests incoming files into the Bronze layer.
3. Silver transformations clean and standardize the ingested data.
4. A typed Silver transformation handles missing values and data type conversion.
5. The Gold layer creates analytical datasets from delivered orders.
6. The resulting datasets support sales analysis and dashboard reporting.

## 📊 Sales Analytics Dashboard

The project also includes an E-Commerce Sales Analytics Dashboard built in Databricks.

The dashboard contains the following analytical sections:

- **Executive Overview** – Overall business performance.
- **Sales Analysis** – Sales trends and performance analysis.
- **Product Analysis** – Product-level performance.
- **Payment Analysis** – Payment-related analysis.
- **Order Lifecycle** – Order status and delivery analysis.

## 🎥 Project Demonstration

Watch the complete project walkthrough, including:

- Databricks pipeline architecture.
- Raw data ingestion.
- Bronze, Silver and Gold transformations.
- Raw and cleaned data.
- Gold analytical datasets.
- E-Commerce Sales Analytics Dashboard.

▶️ **[Watch the Complete Project Demonstration on Google Drive](https://drive.google.com/file/d/1ckaSXrkckBv34uTt98YWxP-VEGvPW-zk/view?usp=sharing)**

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Databricks | Data engineering platform |
| Python | Transformation logic |
| PySpark | Distributed data processing |
| Spark SQL | Data manipulation and transformations |
| Auto Loader | Incremental file ingestion |
| Lakeflow Spark Declarative Pipelines | Declarative pipeline development |
| Medallion Architecture | Layered data organization |

## 📁 Repository Structure

```text
ecommerce-sales-data-engineering/
│
├── transformations/
│   ├── bronze_orders_sdp.py
│   ├── silver_orders_sdp.py
│   ├── gold_orders_sdp.py
│   ├── Gold_delivered_orders.py
│   ├── gold_city_sales.py
│   ├── gold_category_sales.py
│   └── gold_product_sales.py
│
├── README.md
├── REVIEW_NOTES.md
├── .gitignore
└── manifest.mf
```

## 🚀 How to Run the Project

This project was developed in Databricks.

To run the transformations:

1. Access a Databricks workspace.
2. Create or configure a Unity Catalog catalog and schema.
3. Upload the source CSV files to the appropriate landing location.
4. Configure the source path in the Bronze transformation.
5. Import the Python transformation files into your Databricks workspace.
6. Configure a Lakeflow Spark Declarative Pipeline.
7. Configure the required table dependencies and pipeline settings.
8. Run the pipeline and verify the resulting tables.

**Note:** The source dataset and Databricks workspace configuration are not included in this GitHub repository. The project scripts are exported from the Databricks environment.

## 📚 Key Learnings

Through this project, I gained hands-on experience with:

- Building end-to-end data engineering pipelines.
- Ingesting raw data using Databricks Auto Loader.
- Implementing Medallion Architecture.
- Cleaning and standardizing data using PySpark.
- Working with streaming and batch transformations.
- Creating analytical datasets for business reporting.
- Developing sales analytics dashboards.
- Understanding how data engineering supports business intelligence.

## 👩‍💻 Project Information

**Project:** E-Commerce Sales Data Engineering Pipeline

**Platform:** Databricks

**Architecture:** Medallion Architecture (Bronze, Silver and Gold)

**Focus:** Data Engineering & Sales Analytics

---

⭐ If you find this project interesting, feel free to explore the repository and watch the project demonstration.

**Built as part of my Data Engineering learning journey at Innomatics Research Labs.**
