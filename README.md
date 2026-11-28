# waminingresourceandperformance
# WA Mining & Resources Industry Performance Analysis (FY2015–16 to FY2024–25)

## 📌 Project Overview

This project explores Western Australia's mining and resources industry through an end-to-end data analytics approach, combining historical industry performance data with the latest available mining project and mineral resource information.

The objective is to transform publicly available WA Government datasets into meaningful business insights, helping to understand the industry's economic contribution, commodity performance, workforce trends, regional distribution and future development opportunities.

**Key technologies:** SQL Server | T-SQL | Power BI | DAX | ETL | Data Modelling | Geospatial Analysis

---

## 🎯 Business Objectives

The project aims to answer key industry and business questions:

- How has WA's mining industry performed over the past decade?
- Which commodities contribute most significantly to the state's mining economy?
- How have mineral production, export values and commodity prices changed over time?
- What is the mining industry's contribution to employment and economic activity?
- Where are WA's major operating mines and resource projects located?
- What does the current exploration and development pipeline reveal about future opportunities?

---

## 📊 Data Sources

The analysis uses publicly available Western Australian Government datasets, including:

| Data Source | Purpose |
|---|---|
| WA Major Commodities Data | Commodity production, value and performance |
| Historic Mineral and Petroleum Exports | Historical export performance by financial year |
| Mining Employment Reports | Mining workforce and employment trends |
| MINEDEX | Mining projects, operating mines, ownership and mineral resource information |
| WA Economic Indicators | Broader economic context |

**Data coverage:**
- Historical industry performance: FY2015–16 to FY2024–25.
- Mining project and mineral resource information: Latest available MINEDEX dataset.

*Note: MINEDEX represents a current industry snapshot and is not treated as a complete historical time series.*

---

## 🛠️ Technical Implementation

### 1. Data Cleaning & ETL – SQL Server

- Imported multiple raw government datasets into staging tables.
- Cleaned inconsistent commodity names and classifications.
- Standardised reporting periods, measurement units and data formats.
- Identified missing, undisclosed and inconsistent values.
- Restructured datasets for analytical purposes.
- Validated records and checked for potential duplicate counting.

### 2. Database Architecture & Data Modelling

Designed a multi-schema database architecture:

| Schema | Purpose |
|---|---|
| `stg` | Raw and staging datasets |
| `industry` | Historical industry performance datasets |
| `minedex` | Mining projects, sites and mineral resource datasets |
| `analytics` | Analytical views and reporting datasets |

Developed:
- Fact and dimension tables.
- Shared dimensions and mapping tables.
- SQL views for analytical reporting.
- Relationships between datasets with different levels of granularity.

Particular attention was given to data integrity, business definitions and avoiding incorrect aggregation.

### 3. Power BI & Data Visualisation

Developed an interactive Power BI report using DAX measures, dynamic KPIs, comparative analysis and geospatial visualisations.

---

## 📈 Dashboard Structure

The report consists of six analytical sections:

| Page | Analytical Focus |
|---|---|
| 1. Executive Summary | Overall industry performance and key indicators |
| 2. Commodity Performance | Production, export values and commodity trends |
| 3. Economic Contribution & Workforce | Economic significance and mining employment |
| 4. Regional Mining Landscape | Geographic distribution of mining activities |
| 5. Exploration & Development Outlook | Project stages and development pipeline |
| 6. Resources & Mining Geography | Mineral resources and spatial distribution |

---

## 🧠 Key Learning & Challenges

This project provided practical experience in:

- Integrating multiple datasets with different structures and reporting frequencies.
- Designing relational database architecture and analytical data models.
- Understanding mining industry terminology and resource classifications.
- Distinguishing historical industry performance from current project snapshots.
- Applying business logic to ensure meaningful and reliable analysis.
- Using AI-assisted research to explore unfamiliar industry concepts and challenge assumptions.
- Translating complex datasets into business-focused visual insights.

---

## 💻 Technical Skills Demonstrated

| Category | Skills |
|---|---|
| Database | Microsoft SQL Server, T-SQL |
| Data Engineering | ETL, Data Cleaning, Data Transformation |
| Data Modelling | Relational Modelling, Fact & Dimension Tables |
| Business Intelligence | Power BI, DAX, Interactive Dashboards |
| Analytics | Trend Analysis, KPI Development, Comparative Analysis |
| Visualisation | Geospatial Analysis, Data Storytelling |
| Research | Industry Research, AI-Assisted Learning, Data Validation |

---

## 📂 Project Repository Structure

Suggested repository organisation:

```text
WA-Mining-Resources-Analytics/
│
├── README.md
│
├── Data/
│   ├── Raw/
│   └── Processed/
│
├── SQL/
│   ├── 01_Database_Setup/
│   ├── 02_Data_Import/
│   ├── 03_Data_Cleaning/
│   ├── 04_Data_Modelling/
│   └── 05_Analytical_Views/
│
├── PowerBI/
│   └── WA_Mining_Resources_Analysis.pbix
│
├── Screenshots/
│   ├── 01_Executive_Summary.png
│   ├── 02_Commodity_Performance.png
│   ├── 03_Economic_Contribution.png
│   ├── 04_Regional_Mining.png
│   ├── 05_Exploration_Outlook.png
│   └── 06_Resources_Geography.png
│
└── Documentation/
    ├── Data_Dictionary.md
    └── Data_Model.png
```

*Repository structure is a suggested layout and can be adjusted to match the actual uploaded files.*

---

## ⚠️ Data Limitations & Considerations

- Historical datasets may have different reporting periods and measurement units.
- Some records may contain missing, undisclosed or suppressed values.
- Commodity classifications and reporting definitions may change over time.
- MINEDEX data reflects the available snapshot and should not be interpreted as a complete historical record.
- Exploration projects and mineral resources do not necessarily represent future production or economically recoverable reserves.

These limitations have been considered when preparing the analytical datasets and interpreting results.

---

## 🌱 Project Outcome

This project strengthened my ability to approach data analytics from both technical and business perspectives.

Beyond developing SQL queries and interactive dashboards, it reinforced the importance of understanding industry context, validating data, identifying meaningful trends and communicating insights to support business decision-making.

It also deepened my interest in how business analytics, business intelligence and emerging AI capabilities can support commercial decision-making, operational performance and strategic planning within Western Australia's mining, resources and energy sectors.

---

**Project Type:** End-to-End Data Analytics Portfolio Project  
**Industry:** Mining, Resources & Energy  
**Location:** Western Australia, Australia  
**Tools:** SQL Server | Power BI | DAX | T-SQL
