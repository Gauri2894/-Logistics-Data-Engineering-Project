#  Logistics Data Engineering Project using Microsoft Fabric

## 📌 Project Overview

This project demonstrates an end-to-end Logistics Data Engineering pipeline built using Microsoft Fabric, PySpark and SQL. It follows the Medallion Architecture (Bronze, Silver and Gold) to ingest, transform, clean and organize logistics data for analytics and reporting.

The project uses a metadata-driven approach to manage data processing through configuration tables and column mappings, making the pipeline easier to maintain and extend.

## 🎯 Project Objectives

- Build an end-to-end data engineering pipeline.
- Implement Bronze, Silver and Gold layers.
- Perform data ingestion using Microsoft Fabric Lakehouse.
- Transform raw data using PySpark.
- Apply SQL-based configurations and column mappings.
- Create structured Gold-layer tables for analytics.
- Implement reusable, configuration-driven data processing.

## 🏗️ Architecture

The project follows the Medallion Architecture.


              Source CSV Files
               Account.csv
              Equipment.csv
                    |
                    ▼
          Microsoft Fabric
                    |
                    ▼
             BRONZE LAYER
          Raw Data Ingestion
          Data Stored as Delta
                    |
                    ▼
             SILVER LAYER
          Data Cleaning
          Column Renaming
          Data Type Conversion
          Data Transformation
                    |
                    ▼
              GOLD LAYER
          Business-Level Tables
          DIM_ACCOUNT_DETAILS
          FACT_EQUIPMENT
                    |
                    ▼
             Analytics & Reporting


## ⚙️ Technologies Used

| Technology | Purpose |
|---|---|
| Microsoft Fabric | Data engineering platform |
| PySpark | Data processing and transformation |
| SQL | Database operations and configuration |
| Lakehouse | Data storage |
| Delta Tables | Structured data storage |
| Medallion Architecture | Layered data processing |
| Data Pipelines | Workflow orchestration |

## 🔄 Project Workflow

### 1. Bronze Layer – Data Ingestion

- Ingest Account and Equipment CSV files.
- Load raw data into Bronze Lakehouse tables.
- Maintain source data types as strings.
- Add audit columns to track data processing.
- Archive processed source files.

### 2. Silver Layer – Data Transformation

- Read data from Bronze tables.
- Apply column mappings using configuration tables.
- Rename columns into standardized formats.
- Convert columns into appropriate data types.
- Load transformed data into Silver tables.

### 3. Gold Layer – Business Transformation

Create business-ready tables for analytics.

**DIM_ACCOUNT_DETAILS**
- Stores account-related information.
- Filters deleted account records.
- Applies business-friendly column names.
- Generates surrogate keys.

**FACT_EQUIPMENT**
- Stores equipment-related information.
- Filters deleted equipment records.
- Performs business transformations.
- Converts equipment maximum weight from pounds to kilograms.
- Generates surrogate keys.

## 📂 Repository Structure


Logistics-Data-Engineering-Project/
│
├── Data/
│   ├── Account.csv
│   └── Equipment.csv
│
├── Notebooks/
│   ├── bronze_ddl.ipynb
│   ├── Load_Bronze_Initial_Full_Load.ipynb
│   ├── Bronze_To_Silver_Logistic.ipynb
│   ├── GOLD_DDL.ipynb
│   └── Silver_To_Gold.ipynb
│
├── SQL/
│   ├── Bronze_To_Silver_Config_Logistic.sql
│   ├── Silver_To_Gold_Config_1.sql
│   ├── Column_Mapping_Logistic_F.sql
│   └── logistic_DDL_COnfig.txt
│
├── Documentation/
│
└── README.md


## 📊 Project Results

The successfully executed Gold-layer full load produced:

| Gold Table | Records Loaded |
|---|---:|
| DIM_ACCOUNT_DETAILS | 30 |
| FACT_EQUIPMENT | 113 |
| **Total** | **143** |

## 💡 Key Learning Outcomes

- Understanding Microsoft Fabric Lakehouse architecture.
- Implementing Medallion Architecture.
- Working with PySpark and Delta tables.
- Building metadata-driven data pipelines.
- Performing SQL-based data transformations.
- Understanding dimensional and fact table concepts.
- Implementing data ingestion and transformation workflows.

## 🚀 Future Improvements

- Implement incremental data loading.
- Add comprehensive data quality checks.
- Improve pipeline monitoring and error handling.
- Integrate Power BI dashboards.
- Extend the pipeline with additional logistics datasets.

## 👩‍💻 Author

**Gauri Palshikar**

B.Tech Graduate | Computer Science (AI & ML)  
Aspiring Data Engineer

- GitHub: [Gauri2894](https://github.com/Gauri2894)
- LinkedIn: [Gauri Palshikar](https://www.linkedin.com/in/gauri-palshikar-1578962b1/)



⭐ If you find this project interesting, feel free to explore the repository!
