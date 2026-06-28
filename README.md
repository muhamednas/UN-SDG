# 📊 Data Analytics Portfolio — SQL Server & Power BI

An end-to-end data analytics portfolio covering three real-world government datasets. Each project follows the same pipeline: data ingestion into SQL Server, cleaning and transformation via T-SQL, and visualisation through interactive Power BI dashboards.

---

## 📌 Projects at a Glance

| # | Project | Dataset | Period |
|---|---------|---------|--------|
| 1 | 🇬🇧 UK Study & Work Visa Applications | UK Home Office — Managed Migration Historic | 2010–2024 |
| 2 | 🏠 Residential Building Energy Performance — Manchester | UK Government EPC Open Data | 2006–2025 |
| 3 | 🌍 UN Sustainable Development Goals — Global Progress | UN SDG Global Database | 2000–2024 |

---

## 🇬🇧 Project 1 — UK Study & Work Visa Applications

### Overview
Analysis of UK study and work visa sponsorship trends using the UK Home Office Managed Migration Historic datasets, covering **5 million study** and **2 million work** visa applications across nationalities, institution types, industry sectors, and outcomes.

### Dataset
- **Source:** [UK Home Office — Data.gov.uk](https://www.data.gov.uk/)
- **Tables:** `Study_ByInstitutionType` · `Study_ByNationality` · `Work_ByIndustry` · `Work_ByNationality`
- **Database:** `UK_Immigration` (SQL Server)

### Dashboard Features

| Visualization | Description |
|---------------|-------------|
| KPI Cards | Total study apps: **5M** · Total work apps: **2M** · Top nationality: **China** |
| Bar Chart — Top 10 Nationalities | Combined study + work applications by country |
| Line Chart — Study Visa Trends | Application volumes 2010–2024 |
| Line Chart — Work Visa Trends | Application volumes 2010–2023 |
| Clustered Column — Visa Outcomes | Approved, extensions, and unknown outcomes per year |
| Tree Map — Institution Type | Study visa split across Higher Education, FE, Independent, Language schools |
| Tree Map — Industry | Work visa distribution across Health, ICT, Finance, Education, Arts, and more |
| Line Chart — Extensions of Stay | Stay extension trends for both study and work categories |
| Slicers | Year · Nationality · Visa Type · Institution / Industry |

### Key Findings
- **China** leads with ~1.69M total applications (1.61M study + 77K work); **India** follows with ~1.44M
- Study visas peaked in **2023–2024** following a COVID-19 dip in 2020
- Work visas dipped in **2017–2018**, likely linked to Brexit policy uncertainty
- **Higher Education Institutions** dominate study applications at 4,089K
- Top work visa industries: **Health & Social Work, Arts & Recreation, Information & Communication**
- Extensions of stay grew steadily post-2021, indicating increased long-term retention

### SQL Operations

| Operation | Purpose |
|-----------|---------|
| `SELECT INTO` | Create four clean tables from raw imports |
| `CAST(... AS INT)` | Standardise application count data types |
| Column renaming | Align field names across all tables for Power BI relationships |
| String cleaning | Remove spaces and special characters from nationality/industry fields |

### DAX Measures

| Measure | Purpose |
|---------|---------|
| `Nationality_Combined` | UNION table merging study and work nationality data |
| `Study_Extensions` / `Work_Extensions` | Filtered extension-of-stay totals |
| `Top_Nationality_IgnoreNationality` | Dynamic top nationality KPI using TOPN + SUMMARIZE |
| `Total_Study_Applications` / `Total_Work_Applications` | COALESCE-safe KPI card totals |

---

## 🏠 Project 2 — Residential Building Energy Performance — Manchester

### Overview
Analysis of **325,690 EPC certificates** for Manchester residential properties, covering energy costs, CO₂ emissions, building characteristics, and improvement recommendations. Delivered through a **six-tab interactive Power BI dashboard**.

### Dataset
- **Source:** [EPC Open Data — GOV.UK](https://epc.opendatacommunities.org/)
- **Tables:** `certificate_new` · `recommendations_new`
- **Property Types:** Flat · House · Bungalow · Maisonette · Park Home

### Dashboard Features

| Tab | Visualizations |
|-----|---------------|
| **Home** | Dataset scope, EPC rating scale (A–G), navigation |
| **Overview** | Avg cost distribution · CO₂ KPIs · Fuel type bar chart · Building form bar chart |
| **Property Characteristics** | Floor area & height KPIs · Roof description · Lodgements over time · Certificates by tenure |
| **Cost** | Avg total cost by property type · Heating cost by wall type · Lighting cost over time · Current vs potential cost area chart |
| **Energy Efficiency** | CO₂ by property type · Energy consumption trends · EPC rating distribution |
| **Recommendations** | Measure type frequency · Cost savings over time · Potential rating changes |

### Key Findings
- Heating accounts for **71%** of average total costs at **£570.45**; houses average **£951.82** total
- Average CO₂ emissions: **3.18 kg/m²** · Houses: 3.88 · Flats: 2.41 (lowest)
- **Cavity wall** properties show the highest heating costs — a key retrofitting priority
- **C and D** energy ratings dominate; **F and G** properties represent an underserved policy gap
- Most common improvement recommendations: **solar water heating** and **photovoltaic panels (2.5 kWp)**
- **Mid-terrace** is the most common building form (127K certificates)

### SQL Operations

| Operation | Purpose |
|-----------|---------|
| `DROP COLUMN` | Remove unnecessary columns for analysis efficiency |
| Dynamic SQL | Count nulls across all columns programmatically |
| `CREATE PROCEDURE CleanInvalidStrings` | Convert "NO DATA!", "Unknown", "N/A" → NULL across all string columns |
| `CREATE VIEW vw_EPC_Property_Info` | Property identification and location |
| `CREATE VIEW vw_EPC_Energy_Ratings` | Current and potential energy scores |
| `CREATE VIEW vw_EPC_Carbon_Emissions` | CO₂ and environmental impact fields |
| `CREATE VIEW vw_EPC_Costs` | Heating, lighting, hot water costs + savings calculations |
| `CREATE VIEW vw_EPC_Property_Characteristics` | Building form, wall type, roof, tenure, floor area |

### DAX Measures

| Measure | Purpose |
|---------|---------|
| `Total Certificates` | COUNT of all EPC certificate records |
| `Certificates Per Year` | Annual certificate count using inspection date |
| `Total Recommendations` | COUNT of all recommendation records |

---

## 🌍 Project 3 — UN Sustainable Development Goals — Global Progress

### Overview
A global analytics project tracking country-level progress across **poverty, health, and environment** SDG indicators since 2000. Built on a **star schema relational model** in Power BI with advanced DAX measures including YoY change, cumulative totals since 2015, and country rankings.

### Dataset
- **Source:** [UN SDG Global Database](https://unstats.un.org/sdgs/dataportal)
- **Main Table:** `MainSDGData` — `Country_Name` · `Indicator_Name` · `Year` · `Value`
- **Database:** `UN_SDG_DB` (SQL Server)

### Data Model — Star Schema

```
DimCountry ───┐
DimIndicator ──┼──► MainSDGData (Fact Table)
DimYear ───────┘
```

### Dashboard Features

| Page | Visualizations |
|------|---------------|
| **Global Overview** | YoY change KPI · Cumulative since 2015 · Average value · Indicator rank · Trend line · Country table · World map |
| **Country Insights** | Cumulative KPI · Indicator rank · Progress % · Waterfall chart · Country comparison bar chart |
| **Indicator Deep Dive** | Value vs Target scatter · Total value line chart · Country performance table |
| **SDG Goal Summary** | Sum of targets · Average value · Cumulative KPI · Yearly average bar chart |
| **Indicator Details** | Yearly change · Average of value · Indicator rank · Data source table |

### Key Findings
- **Germany** ranks #1 in the dataset with an average value of 298.71, surging from 123.50 (2022) to 1,321.29 (2023)
- **USA** leads the country comparison chart by average indicator value
- **China** holds rank 135 with an average of 31.58 and a fluctuating trend across 2000–2023
- **Asia** as a region records 210 targets with an average value of 100.85
- Cumulative value since 2015 across all countries: **593.92K**
- Yearly averages peaked in **2001 (188.96)** and reached a low in **2024 (4.69)**

### SQL Operations

| Operation | Purpose |
|-----------|---------|
| `CREATE TABLE MainSDGData` | Define the central fact table schema |
| `UPDATE ... SET Value = 0` | Replace missing numeric values |
| `UPDATE ... SET Country_Name = 'Unknown'` | Replace missing text values |
| `UPDATE` with `WHERE Country_Name IN (...)` | Standardise country name variants (e.g. "USA" → "United States") |
| `EXEC sp_rename` | Rename columns consistently across all staging tables |
| `INSERT INTO MainSDGData ... SELECT` | Consolidate all cleaned staging tables into the fact table |
| `CREATE VIEW vw_AllSDGData` | Unified analytical view as the Power BI data source |

### DAX Measures

| Measure | Purpose |
|---------|---------|
| `Average Value` | AVERAGE of MainSDGData[Value] |
| `YoY Change` | Year-over-year difference using SELECTEDVALUE + CALCULATE |
| `All Cumulative Since 2015` | SUM filtered to Year >= 2015 using FILTER + ALL |
| `Progress %` | DIVIDE of current average vs most recent year average |
| `Indicator Rank` | RANKX over all countries by average value (DESC) |

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| SQL Server (SSMS) | Data storage, import, cleaning, views, stored procedures |
| Power BI Desktop | Data modelling, DAX measures, interactive dashboards |
| T-SQL | SELECT INTO, CREATE VIEW, UPDATE, ALTER TABLE, EXEC sp_rename |
| DAX | KPIs, time intelligence, rankings, cumulative measures |
| CSV / Excel | Raw data sources |

---

## 🌐 Data Sources

| Project | Source |
|---------|--------|
| UK Visa Analysis | [UK Home Office — Data.gov.uk](https://www.data.gov.uk/) |
| Manchester EPC | [EPC Open Data — GOV.UK](https://epc.opendatacommunities.org/) |
| UN SDG Progress | [UN SDG Global Database](https://unstats.un.org/sdgs/dataportal) |

---

*Developed as part of a university coursework module.*
