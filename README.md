# 🦠 Europe's Antibiotic Crisis: Prescribing Today, Resisting Tomorrow

### A data analytics project examining the relationship between antibiotic consumption patterns and antimicrobial resistance across 30 European countries (2012–2021)

[![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com)
[![Microsoft Excel](https://img.shields.io/badge/Microsoft-Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)](https://microsoft.com/excel)
[![Data Source](https://img.shields.io/badge/Data-ECDC%20%7C%20Eurostat-003399?style=for-the-badge)](https://ecdc.europa.eu)
[![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)

---

## 📋 Table of Contents

1. [Project Overview](#project-overview)
2. [Key Features](#key-features)
3. [Highlights](#highlights)
4. [Insights](#insights)
5. [Full Report](#full-report)
6. [Usage](#usage)
7. [Contribution](#contribution)
8. [Conclusion](#conclusion)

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

### 🔧 Excel — Data Engineering and Master Table Architecture

The analytical foundation of this project was built entirely in Microsoft Excel through a multi-sheet, formula-driven data architecture:

**Multi-Source Data Integration**
- Downloaded and consolidated raw data from four independent public health surveillance systems (ECDC ESAC-Net, ECDC EARS-Net, Eurostat Healthcare Expenditure, Eurostat Physician Density) into a single unified master table
- Standardized country naming conventions across datasets using custom lookup tables, resolving mismatches between ECDC and Eurostat country codes (e.g., Czechia vs Czech Republic, EL vs Greece)

**Advanced Formula Engineering**
- Built cross-sheet `INDEX MATCH` formulas with multi-criteria lookup to dynamically pull antibiotic consumption values from separate ESAC antibiotic-class sheets (D1–D17) into the master table, eliminating manual data entry across 660+ rows
- Engineered `IFERROR`, `IF`, `OR`, `AND`, `ISERROR` nested logic chains to handle missing data gracefully — treating blank hospital sector data as community-only proxies (validated by ECDC's own methodology showing ~91% community consumption share)
- Developed `SUMIFS`, `AVERAGEIFS`, `COUNTIFS`, `MINIFS`, `MAXIFS` formulas across multiple tables to calculate country-level averages, trend measurements, and minimum/maximum year detection while excluding missing-data markers

**3-Year Lag Column Construction**
- Engineered a key-based lookup lag formula using concatenated Country+Year keys to prevent cross-country contamination — a robust alternative to naive OFFSET-based approaches that fail at country boundaries in long-format data
- Structured lag analysis correctly distinguishes between "missing data" (coded as 0) and "insufficient prior data" (rows where Year T-3 predates the dataset window), ensuring statistical integrity throughout

**Master Table Architecture**
- Designed and populated a 660-row long-format master table (30 countries × 11 years × 2 antibiotic-bacteria pairings) with 12 analytical columns
- Maintained parallel summary tables at the country-year level (330 rows) and country level (30 rows) to serve different analytical purposes without data duplication
- Built a dedicated `Data_Notes` log sheet documenting every data quality decision — missing years by country, indicator methodology differences (EARS-Net's "non-wild-type" classification for S. pneumoniae vs standard R% for E. coli), and COVID-19 distortion flags for 2020–2021

**Stewardship Composite Score**
- Engineered a three-component composite stewardship score using min-max normalization (0–100 scale) across Avg_Total_Consumption, Trend_Pct_Change, and Avg_Combined_Resistance
- Applied `MAXIFS`/`MINIFS` with exclusion conditions to remove missing-data countries from the normalization range, preventing artificially distorted scores for data-available countries
- Implemented `COUNTIF`-based majority-zero detection to handle edge cases where 2 of 3 score components are missing, defaulting to 0 rather than producing misleading partial averages

**Data Completeness Transparency**
- Added a `Years_of_Data` column per country (using `COUNTIFS` with non-zero exclusion) to make sample size differences visible and defensible
- Implemented a `Has_Data` binary flag column (0/1) to enable clean exclusion of data-insufficient countries from visualizations without deleting their rows from the audit trail

---

### 📊 Power BI — Interactive Dashboard and Visual Analytics

**Data Modelling and Transformation**
- Imported six Excel sheets as separate Power BI tables, establishing a clean data model with defined relationships
- Used **Power Query (Transform Data)** to inspect, validate, and apply data type corrections across all imported tables — converting text-formatted year columns to integers, standardizing decimal precision, and removing auto-generated index columns

**DAX Measures for Dynamic Analytics**
- Authored custom **DAX (Data Analysis Expressions)** measures for key calculated metrics:
  - `Avg_Total_Consumption` — population-weighted average with zero-exclusion filter
  - `Avg_Combined_Resistance` — cross-pairing resistance average with AVERAGEX iteration
  - `Trend_Pct_Change` — first-to-last valid year percentage change using CALCULATE with dynamic year filters
  - `Consumption_Score`, `Trend_Score`, `Resistance_Score` — normalized 0–100 composite score components
  - `Composite_Stewardship_Score` — weighted average of three normalized components
  - `Has_Data_Flag` — binary measure filtering countries with insufficient data from visualizations

**Calculated Columns**
- Added a **Region** calculated column using nested DAX `IF`/`OR` logic to classify all 30 countries into Northern, Western, Southern, and Eastern European groupings — enabling color-coded regional segmentation across all 10 dashboard visuals

**Visual Design and Dashboard Architecture**
- Built a four-section narrative dashboard with section header text boxes, KPI cards, subtitle annotations, and a data-source footer
- Designed **10 coordinated visualizations** across four analytical sections:
  - Horizontal bar chart (country consumption ranking)
  - Stacked bar chart (hospital vs community split)
  - 3 scatter plots with trend lines (lag analysis — total, FQ-Ecoli, Penicillin-Spneumoniae)
  - 4 scatter plots (healthcare spend and physician density drivers)
  - Horizontal bar chart (stewardship composite rankings)
- Applied consistent **region-based color encoding** across all visuals (Northern=green, Western=purple, Southern=red, Eastern=orange) using Format → Data Colors for each series

**Interactivity and Cross-Filtering**
- Configured a **Region slicer** enabling dynamic cross-filtering across all 10 charts simultaneously — clicking a region filters every visualization on the dashboard in real time
- Applied **visual-level filters** on each scatter chart to exclude countries with zero consumption or resistance values from the plotted range, maintaining analytical accuracy without modifying underlying data
- Added **trend lines** with R² display to all lag scatter plots via the Analytics pane, providing quantitative correlation strength indicators directly on each chart

**Data Labels and Annotation**
- Enabled data labels on scatter plots with country name display, configuring label positioning to minimize overlap
- Added floating **text box annotations** on key charts highlighting specific country outliers (Greece as highest consumer, Netherlands as consistent outperformer)

---

## Highlights

- 🌍 **30 European countries** analyzed across 10 years of surveillance data
- 📅 **3-year lag analysis** — a novel temporal pairing showing consumption in 2012–2018 predicts resistance in 2015–2021
- 🧮 **660-row master table** engineered from scratch using multi-source cross-sheet INDEX MATCH formulas
- 🏆 **Composite stewardship score** built from min-max normalized components across consumption, trend, and resistance dimensions
- 📉 **91% community consumption share** confirmed from raw data — validating the community-only proxy methodology for countries with missing hospital data
- 🦠 **Two bacteria-antibiotic pairings** analyzed: Fluoroquinolone-E.coli (high confidence) and Penicillin-S.pneumoniae (moderate confidence)
- 🔬 **Population-level ecological association** framing — methodologically consistent with published ECDC AMR surveillance research
- 🗂️ **Full data provenance** — every analytical decision documented in a dedicated Data_Notes log sheet

---

## Insights

### 01 The Geographic Divide
Southern European countries (Greece, Cyprus, Spain, Italy) consistently prescribe 2–3x more antibiotics than Northern European countries (Netherlands, Sweden, Denmark, Finland). This gap has persisted across the entire 2012–2021 observation window despite EU-wide stewardship targets.

**Key finding:** Community prescribing — not hospital use — drives this divide. Community consumption accounts for approximately 91% of total antibiotic use (confirmed from raw ESAC-Net data), meaning GP prescribing behavior and patient-demand culture are the primary levers for policy intervention.

### 02 The Lag Effect
A positive association between lagged antibiotic consumption and resistance is observed at the population level. The relationship is most consistent in Eastern and Southern Europe and directionally consistent overall — though regional heterogeneity (particularly Western Europe, where France's national campaign success partially decouples consumption from resistance) suggests stewardship policy can meaningfully modify the trajectory.

**Key finding:** The 3-year lag correlation is stronger than the same-year correlation, supporting the interpretation that prescribing behavior has delayed consequences that take years to manifest in measurable resistance burden — making the crisis systematically underestimated by same-year surveillance comparisons.

### 03 Prescribing Drivers
Neither healthcare spending nor physician density shows a strong or consistent relationship with antibiotic consumption or resistance rates across Europe:
- **Spend vs Consumption:** Mixed picture — moderate negative link in Western Europe, absent elsewhere
- **Spend vs Resistance:** Weak negative link overall — higher-spending countries show somewhat lower resistance, likely reflecting broader infection control infrastructure
- **Physicians vs Consumption:** No meaningful relationship — Greece's paradox (most physicians per capita, highest consumption) exemplifies the disconnect
- **Physicians vs Resistance:** No meaningful relationship — resistance is driven by prescribing behavior and stewardship culture, not doctor supply

**Key finding:** Resources alone do not explain Europe's prescribing crisis. Policy, culture, and patient expectations are stronger drivers than healthcare investment — which makes behavioral and legislative stewardship interventions the most actionable lever.

### 04 Stewardship Rankings
The composite stewardship score (combining average consumption, decade-long improvement trend, and average resistance burden into a normalized 0–100 scale) reveals a stark tiering across European regions. Northern European countries dominate the top of the ranking. Southern European countries consistently occupy the bottom. Certain Eastern European countries show strong trend scores (significant improvement over the decade) despite high absolute consumption — suggesting policy interventions are beginning to take effect.

**Key finding:** Stewardship performance is not simply a function of wealth or development level. Policy commitment and prescribing culture explain the divergence between similarly-resourced countries with very different AMR trajectories.

---
<img width="1116" height="817" alt="image" src="https://github.com/user-attachments/assets/98b0213c-f470-44b3-939c-08565da7f761" />


## Full Report

> 📂 The complete Power BI dashboard file (`.pbix`) and the Excel master table (`.xlsx`) are available in this repository.

| File | Description |
|---|---|
| `AMR_Dashboard.pbix` | Power BI Desktop dashboard — all 10 visualizations, 4 sections, DAX measures |
| `Master_Table.xlsx` | Excel data engineering file — all source sheets, master table, stewardship scores, data notes |
| `Raw_Data/ESAC_raw.xlsx` | ECDC ESAC-Net raw consumption data (community and hospital, 7 antibiotic classes) |
| `Raw_Data/EARS_Ecoli_FQ.csv` | ECDC EARS-Net E. coli fluoroquinolone resistance data |
| `Raw_Data/EARS_Spneumoniae_Pen.csv` | ECDC EARS-Net S. pneumoniae penicillin resistance data |
| `Raw_Data/Eurostat_Healthcare.xlsx` | Eurostat healthcare expenditure per capita |
| `Raw_Data/Eurostat_Physicians.xlsx` | Eurostat physician density per 100k inhabitants |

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
