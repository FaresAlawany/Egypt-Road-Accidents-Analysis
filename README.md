# Egypt Road Accidents Analysis | Data Analytics & Business Intelligence

An end-to-end data analysis project exploring road traffic accidents in Egypt from 2022 to 2025, using official data published by the Central Agency for Public Mobilization and Statistics (CAPMAS).

The project focuses on analyzing road accident injuries and deaths, identifying trends across time and governorates, and understanding how accident outcomes vary by gender, age groups, road users, and vehicle types.

The analysis combines Python, SQL, Excel, Power Query, Power Pivot, and Power BI to transform raw government reports into structured data and interactive dashboards.

---

## Project Overview

Road traffic accidents are an important public safety issue. Understanding their patterns and distribution can help highlight the groups, locations, and periods most affected.

The main objective of this project is to transform official accident statistics into meaningful insights through a structured data analysis workflow.

The analysis covers:

- Road accident injuries and deaths.
- Yearly and monthly trends.
- Geographic distribution across Egyptian governorates.
- Gender and age group analysis.
- Road-user categories.
- Vehicle types and accident outcomes.

**Data Source:** Central Agency for Public Mobilization and Statistics (CAPMAS), Egypt.

**Analysis Period:** 2022–2025.

---

## Project Workflow

The project followed an end-to-end data analysis workflow:

1. **Data Collection:** Obtained official road accident reports from CAPMAS.
2. **Data Understanding:** Reviewed the available reports and identified relevant tables and indicators.
3. **Data Cleaning:** Extracted, organized, and standardized the data using Python and Power Query.
4. **Data Modeling:** Designed a Galaxy Schema to organize the analytical datasets.
5. **Data Analysis:** Used SQL and analytical tools to investigate trends and patterns.
6. **Dashboard Development:** Built interactive dashboards using Excel and Power BI.
7. **Insights & Reporting:** Identified important findings and presented the results through visualizations.

---

## Data Analysis

The analysis explores road accident outcomes from multiple perspectives:

| Analysis Dimension | Focus |
|---|---|
| Time Analysis | Yearly and monthly trends |
| Geographic Analysis | Comparison across governorates |
| Gender Analysis | Distribution of injuries and deaths by gender |
| Age Group Analysis | Identifying the most affected age categories |
| Road Users | Comparing different road-user categories |
| Vehicle Types | Analyzing accident outcomes by vehicle category |
| Accident Outcomes | Comparing injuries and deaths |

---

## Key Findings

The analysis revealed several important findings:

- Road accident injuries increased from **76,362 in 2024** to **84,553 in 2025**.
- Road accident deaths increased from **5,260 in 2024** to **5,829 in 2025**.
- **Dakahlia** recorded the highest number of road accident injuries among governorates in 2025, with **17,975 injuries**.
- **October** recorded the highest number of road accident injuries in 2025, with **8,245 injuries**.
- **March** recorded the highest number of road accident deaths in 2025, with **583 deaths**.
- Accident outcomes also varied across age groups, gender, road-user categories, and vehicle types.

These findings highlight differences in accident outcomes across time, locations, and population groups.

---

## Data Modeling

A **Galaxy Schema** was used to organize the analytical data model.

This approach supports multiple analytical datasets and shared dimensions, making it easier to analyze accident injuries and deaths from different perspectives.

The model was designed to support structured analysis and interactive reporting in Power BI.

---

## Dashboards

The project includes dashboards developed using Microsoft Excel and Power BI.

### Excel Dashboard

The Excel dashboard provides an analytical view of the accident statistics and helps explore the main indicators and trends.

![Excel Dashboard](Dashboards/Excel_dashboards.png)

### Power BI Dashboard

The Power BI dashboard provides an interactive reporting experience, allowing users to explore accident data across different dimensions and compare results.

![Power BI Dashboard](Dashboards/Power%20bi_dashboards.png)

---

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Microsoft Excel | Data organization and dashboard development |
| Power Query | Data cleaning and transformation |
| Power Pivot | Data modeling |
| Microsoft Power BI | Interactive dashboards and data visualization |
| Python | Data cleaning and preparation |
| SQL | Database design and data analysis |

---

## Repository Structure

```text
Egypt-Road-Accidents-Analysis/
│
├── Data/
│   ├── DATA 2022.pdf
│   ├── DATA 2023.pdf
│   ├── DATA 2024.pdf
│   ├── DATA 2025.pdf
│   ├── DIRTY_Data.xlsx
│   └── Cleaning_Data+Dashboard.xlsx
│
├── Dashboards/
│   ├── Excel_dashboards.png
│   └── Power bi_dashboards.png
│
├── Power bi/
│   └── Traffic Pulse report.pbix
│
├── Python/
│   └── Python cleaning.ipynb
│
├── SQL/
│   └── road_accident_analysis.sql
│
└── README.md
```

---

## Project Outcome

This project demonstrates a complete data analysis workflow, starting with official government reports and ending with interactive dashboards and business-oriented insights.

It showcases practical experience in:

- Data cleaning and transformation.
- Exploratory data analysis.
- SQL querying and database design.
- Data modeling using Galaxy Schema.
- KPI analysis and dashboard development.
- Presenting analytical findings through data visualization.

---

## Author

**Fares Mohamed**

Aspiring Data Engineer | Data Analytics & Business Intelligence

- GitHub: [@FaresAlawany](https://github.com/FaresAlawany)
- LinkedIn: [Fares Mohamed](https://linkedin.com/in/faresalawany/)

---

If you find this project useful, feel free to star the repository!
