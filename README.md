# HR Analytics — Power BI Case Study (Atlas Labs)

**Project type:** Power BI case study   
**Author:** Md Deniad Alam
**Date:** 04-02-2026

---

## Overview

This repository contains a Power BI case study that analyzes Human Resources data for a fictional company called **Atlas Labs**. The goal is to build a reusable, well-modeled Power BI report that helps HR stakeholders monitor key HR metrics (headcount, attrition, hiring trends) and understand factors that influence attrition. The project follows a hands-on case-study workflow: import data, build a data model, create DAX measures, and design report pages with clear visualizations and a branded navigation bar. :contentReference[oaicite:0]{index=0}

---

## Objectives

- Import HR tables and build a clean star-like data model.  
- Perform exploratory data analysis (EDA) on demographic and performance characteristics.  
- Create robust DAX measures to compute headcount, active vs inactive employees, attrition rates (overall and date-based), and rating/satisfaction measures using `USERELATIONSHIP()` where applicable.  
- Create UX-focused report pages and visuals to communicate insights (cards, line charts, combo charts, stacked columns). :contentReference[oaicite:1]{index=1}

---

## Dataset

- The dataset is a fictitious HR dataset for **Atlas Labs** (provided with the DataCamp case study). It includes tables such as `DimEmployee`, `DimDate`, `FactPerformanceRating`, `DimRatingLevel`, and `DimSatisfiedLevel`. Use this dataset or an anonymized equivalent for your PBIX. :contentReference[oaicite:2]{index=2}

---

## What’s included in this repo

/ (root)
├── HR_Attrition_AtlasLabs.pbix        # Power BI report (recommended to include if allowed)
├── data/                              # (Optional) CSVs or sample data extracts
├── images/                            # Dashboard screenshots for README
├── README.md                          # This file
└── docs/                              # Explanations, model diagrams, DAX snippets




> If you cannot commit the `.pbix` due to privacy or license policies, include screenshots (`images/`) and a thorough README instead.

---

## Report pages & key visuals

Each report page contains a navigation bar (rectangle with `#05192d` background and `#03ef62` text), page title, and a set of visuals. Example pages you can include:

- **Overview**
  - KPI cards: `TotalEmployees`, `ActiveEmployees`, `InactiveEmployees`, `Attrition Rate`
  - Trend chart: `TotalEmployeesDate` (by `DimDate[Year]`)
- **Attrition Analysis**
  - Combo chart: `% Attrition Rate` (line) + `TotalEmployees` (columns) by `BusinessTravel` — renamed *“Attrition by Travel Frequency”*
  - Clustered column: `% Attrition Rate` by `OverTime` — renamed *“Attrition by Overtime Requirement”*
- **Demographics**
  - Stacked column: `TotalEmployees` by `AgeBins` (created in Power Query)
- **Performance & Satisfaction**
  - Line charts: `SelfRating` and `ManagerRating` by year
  - Cards / Matrix: `EnvironmentSatisfaction`, `RelationshipSatisfaction`, `WorkLifeBalance` (measures using `USERELATIONSHIP()`)
- **Employee Details**
  - Slicer: `FullName` (Single select + Search enabled, titled *Select employee*)
  - Cards: `LastReviewDate`, `NextReviewDate`

---

## Key modeling & transformation steps

1. **Power Query**
   - Import tables and perform any necessary type conversions.
   - Create `AgeBins` via a conditional column (bins: `<20`, `20-29`, `30-39`, `40-49`, `50+`).
   - Rename and clean columns for clarity.

2. **Data Model**
   - Build relations between `DimDate`, `DimEmployee`, and `FactPerformanceRating`.
   - Keep only one active date relationship for facts (use inactive date relationships for role-playing dates like HireDate and activate them inside measures with `USERELATIONSHIP()`).

3. **Calculated columns**
   - `FullName = DimEmployee[FirstName] & " " & DimEmployee[LastName]`

---

## Important DAX measures (examples)

> These examples are ready to paste into your **_Measures** table. Adjust table/column names to match your model.

### Headcount & attrition
```DAX
TotalEmployees :=
COUNTROWS( DimEmployee )   -- or an equivalent measure you prefer

ActiveEmployees :=
CALCULATE( [TotalEmployees], DimEmployee[Attrition] = "No" )

InactiveEmployees :=
CALCULATE( [TotalEmployees], DimEmployee[Attrition] = "Yes" )

-- Date-aware totals using inactive hire-date relationship
TotalEmployeesDate :=
CALCULATE( [TotalEmployees],
    USERELATIONSHIP( DimDate[Date], DimEmployee[HireDate] ) )

InactiveEmployeesDate :=
CALCULATE( [InactiveEmployees],
    USERELATIONSHIP( DimDate[Date], DimEmployee[HireDate] ) )

% Attrition Rate :=
DIVIDE( [InactiveEmployees], [TotalEmployees] )

% Attrition Rate Date :=
DIVIDE( [InactiveEmployeesDate], [TotalEmployeesDate] )


Ratings & satisfaction (activate relationships inside measures)
SelfRating =
CALCULATE(
    MAX( FactPerformanceRating[SelfRating] ),
    USERELATIONSHIP( FactPerformanceRating[SelfRating], DimRatingLevel[RatingLevel] )
)

ManagerRating =
CALCULATE(
    MAX( FactPerformanceRating[ManagerRating] ),
    USERELATIONSHIP( FactPerformanceRating[ManagerRating], DimRatingLevel[RatingLevel] )
)

EnvironmentSatisfaction =
CALCULATE(
    MAX( FactPerformanceRating[EnvironmentSatisfaction] ),
    USERELATIONSHIP( FactPerformanceRating[EnvironmentSatisfaction], DimSatisfiedLevel[SatisfactionLevel] )
)
-- and similarly for RelationshipSatisfaction and WorkLifeBalance



Review dates
LastReviewDate =
IF(
    MAX( FactPerformanceRating[ReviewDate] ) = BLANK(),
    "No Review Yet",
    FORMAT( MAX( FactPerformanceRating[ReviewDate] ), "MM/dd/yyyy" )
)

NextReviewDate =
VAR reviewOrHire =
    IF(
        MAX( FactPerformanceRating[ReviewDate] ) = BLANK(),
        MAX( DimEmployee[HireDate] ),
        MAX( FactPerformanceRating[ReviewDate] )
    )
RETURN
FORMAT( reviewOrHire + 365, "MM/dd/yyyy" )


### How to run / review this project

Clone this repository.

Open My Work.pbix in Power BI Desktop.


Credits & sources

Case Study: HR Analytics in Power BI — DataCamp (Atlas Labs dataset, course materials).

Supporting PDF & webinar materials (DataCamp resources).

Community write-ups and walkthroughs used as inspiration (personal blog / Medium posts).
