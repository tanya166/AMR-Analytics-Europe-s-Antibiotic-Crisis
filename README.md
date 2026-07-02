# 🦠 Europe's Antibiotic Crisis: Prescribing Today, Resisting Tomorrow

### A data analytics project examining the relationship between antibiotic consumption patterns and antimicrobial resistance across 30 European countries (2012–2021)

[![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com)
[![Microsoft Excel](https://img.shields.io/badge/Microsoft-Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)](https://microsoft.com/excel)
[![Data Source](https://img.shields.io/badge/Data-ECDC%20%7C%20Eurostat-003399?style=for-the-badge)](https://ecdc.europa.eu)
[![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)

---

## 📑 Table of Contents

- Project Overview
- Key Features
  - 🔧 Excel — Data Engineering & Master Table Architecture
  - 📊 Power BI — Interactive Dashboard & Visual Analytics
- Dashboard Preview
- Full Report
- Project Structure
- Usage
  - Prerequisites
  - Getting Started
---

## Project Overview

Antimicrobial resistance (AMR) is one of Europe's most urgent and underreported public health crises — claiming an estimated **35,000 lives annually** across the EU/EEA. Yet the relationship between how countries prescribe antibiotics today and the resistance patterns that emerge years later remains poorly understood at the population level.

This project presents a rigorous, end-to-end data analytics investigation into antibiotic consumption and resistance dynamics across **30 European countries over a 10-year period (2012–2021)**. By engineering a novel **3-year lag analysis** — pairing consumption data from 2012–2018 against resistance outcomes in 2015–2021 — the project surfaces a delayed but consistent causal association that standard same-year comparisons fail to capture.

The analysis spans four analytical tiers:

| Tier | Focus |
|---|---|
| 01 | The Geographic Divide — North vs South prescribing gap |
| 02 | The Lag Effect — consumption today, resistance tomorrow |
| 03 | Prescribing Drivers — spend, physician density, stewardship |
| 04 | Stewardship Rankings — composite efficiency score for all 30 countries |

**Tools used:** Microsoft Excel (data engineering, master table architecture, formula-driven transformation), Power BI Desktop (interactive dashboard, DAX measures, cross-filter analytics)

**Data sources:** ECDC ESAC-Net (antimicrobial consumption), ECDC EARS-Net (antimicrobial resistance), Eurostat (healthcare expenditure, physician density)

---

## Key Features

### 🔧 Excel — Data Engineering & Master Table Architecture

The analytical foundation was built entirely in Microsoft Excel through a multi-sheet, formula-driven ETL workflow.

**Multi-Source Data Integration**
- Consolidated raw data from ECDC ESAC-Net, ECDC EARS-Net, and Eurostat into a unified analytical model.
- Standardized country names and identifiers across datasets using custom lookup tables, resolving inconsistencies between surveillance systems.

**Advanced Formula Engineering**
- Built dynamic cross-sheet `INDEX MATCH` lookups to integrate antibiotic consumption, resistance, and healthcare indicators into a 660-row master table.
- Engineered robust logic using `IFERROR`, `IF`, `SUMIFS`, `AVERAGEIFS`, `COUNTIFS`, `MINIFS`, and `MAXIFS` to automate calculations, validate data quality, and handle missing values.

**3-Year Lag Analysis**
- Developed a key-based Country-Year lookup to accurately align historical antibiotic consumption with resistance observed three years later, avoiding cross-country mismatches and preserving analytical integrity.

**Master Data Model**
- Designed a normalized 660-row master table with supporting country-level summary tables and a dedicated `Data_Notes` audit sheet documenting methodology, assumptions, and data quality decisions.

**Composite Stewardship Score**
- Built a three-component stewardship index using min-max normalization across antibiotic consumption, prescribing trends, and antimicrobial resistance.
- Implemented validation logic to exclude incomplete records and prevent distorted country rankings.

**Data Transparency**
- Added completeness metrics and data availability flags, enabling reliable filtering while maintaining a complete analytical audit trail.

---

### 📊 Power BI — Interactive Dashboard & Visual Analytics

***ER Diagram***
<img width="1116" height="817" alt="image" src="https://github.com/user-attachments/assets/98b0213c-f470-44b3-939c-08565da7f761" />

**Data Modelling**
- Imported and modelled multiple datasets with defined relationships, using Power Query to validate data types, standardize fields, and prepare analytical tables.

**DAX Analytics**
- Developed custom DAX measures for consumption, resistance, trend analysis, normalization, stewardship scoring, and dynamic filtering, enabling fully interactive report calculations.

**Dashboard Design**
- Designed a four-section analytical dashboard comprising **10 coordinated visualizations**, KPI cards, narrative annotations, trend lines, and region-based storytelling.

**Interactivity**
- Implemented dynamic slicers, cross-filtering, visual-level filters, and regression trend lines to support exploratory analysis across countries, regions, and stewardship indicators.

**Visualization & Storytelling**
- Applied consistent regional colour encoding, country-level annotations, and explanatory insights to transform surveillance data into an executive-style analytical dashboard.
---

<img width="900" height="721" alt="image" src="https://github.com/user-attachments/assets/a09e6dc7-83ba-4b8c-8004-070e971818d9" />
<img width="905" height="610" alt="image" src="https://github.com/user-attachments/assets/2308364f-6780-46a9-8afe-d5e2e2ea5d66" />
<img width="900" height="775" alt="image" src="https://github.com/user-attachments/assets/019bfb97-5aec-44d7-a2d7-f809feb19a07" />
<img width="892" height="407" alt="image" src="https://github.com/user-attachments/assets/a7d0c0a5-31be-4ace-b427-2e8bf78f0197" />





## Full Report

> 📂 The complete Power BI dashboard file (`.pbix`) and the Excel master table (`.xlsx`) are available in this repository.

## 📂 Project Structure

| File / Folder | Description |
|---|---|
| `Final_Output/AMR Dashboard.pbix` | Power BI dashboard containing all report pages, DAX measures, calculated columns, and interactive visualizations. |
| `Final_Output/Book1.xlsx` | Master Excel workbook containing the integrated dataset, stewardship score calculations, data transformations, and supporting analysis. |
| `Raw_Data/ESAC_raw.xlsx` | ECDC ESAC-Net antibiotic consumption dataset (community and hospital settings). |
| `Raw_Data/EARS_raw (E.coli-Fluoro).csv` | ECDC EARS-Net *Escherichia coli* fluoroquinolone resistance dataset. |
| `Raw_Data/EARS_raw (SP-P).csv` | ECDC EARS-Net *Streptococcus pneumoniae* penicillin non-wild-type isolates dataset. |
| `Raw_Data/Eurostat_healthcare.xlsx` | Eurostat healthcare expenditure per capita dataset. |
| `Raw_Data/Eurostat_physicians.xlsx` | Eurostat physician density dataset. |
| `Notes/Dataset_Overview_and_Stewardship_Score_Methodology.docx` | Documentation describing the datasets, stewardship score methodology, and analytical approach. |
| `Notes/Project_Methodology_and_Data_Rules.docx` | Data cleaning, transformation rules, assumptions, and project methodology documentation. |
---

## Usage

### Prerequisites
- Microsoft Excel 2016 or later (for formula compatibility — MAXIFS, MINIFS, IFS functions required)
- Power BI Desktop (free) — download at [powerbi.microsoft.com](https://powerbi.microsoft.com/desktop)

### Getting Started

**Step 1 — Clone the repository**
```bash
git clone https://github.com/[your-username]/europe-amr-analysis.git
cd europe-amr-analysis
```

**Step 2 — Open the Excel master table**
