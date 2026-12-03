# Smoking and Health Analysis — Power BI starter kit

This folder contains Power Query and DAX definitions plus a report layout guide for the Sapphire IQ educational project. The patient CSV is intentionally **not included** in this public repository; it contains patient-level health information.

## Load the local data

1. In Power BI Desktop, create a **Text** parameter named `pCsvPath` and set its current value to the local path of `Smoking_Health_Analysis.csv`.
2. Create a blank query, open **Advanced Editor**, and paste `Smoking-Health-Analysis-PowerQuery.m`.
3. Name the query/table `Patients`, then apply the query.
4. Create the calculated columns and measures in `Smoking-Health-Analysis-DAX.dax` on the `Patients` table.
5. Sort `Age Group` by `Age Group Order`, `BP Risk Category` by `BP Risk Order`, and `Smoking Exposure Level` by `Smoking Exposure Order`.

The Power Query transformation sets explicit types and otherwise retains source rows and values.

## Suggested report layout

### Overview

- KPI cards: Total Patients, Current Smokers, Patients with Recorded Organ, Patients with Recorded Condition.
- Donut: patient count by `Smoking_Status`.
- Column chart: Average Cigarettes per Day by `Smoking_Status`.
- Line chart: Total Patients by `Diagnosis_Date` (month/year hierarchy).

### Health indicators

- Stacked bar: patient count by `Diagnosed_Organ`, split by `Health_Condition`.
- Column chart: Average Cholesterol (mg/dL) by `BP Risk Category`.
- Scatter: systolic versus diastolic blood pressure, with patient count in tooltips.

### Demographics and exposure

- Bar chart: Current Smokers by `Age Group`.
- Stacked column: patients with recorded conditions by `Smoking Exposure Level`, split by `Health_Condition`.
- Slicers: `Gender`, `Region`, `Age Group`, `Smoking_Status`, and `Diagnosis_Date`.

Use the standard Power BI cross-filter interactions so slicers and selections update all visuals. Sort category axes by their corresponding order columns where provided.

## Interpretation and privacy

- Blood-pressure bands use descriptive thresholds: Lower Range is systolic <120 and diastolic <80; Elevated is systolic 120–129 and diastolic <80; High is systolic ≥130 or diastolic ≥80. These are exploratory labels, not clinical advice or diagnoses.
- Estimated pack-years are calculated as cigarettes per day × years smoking ÷ 20. Exposure bands are analysis groupings, not medical risk classifications.
- The report describes patterns in the supplied dataset; it does not establish that smoking causes a condition.
- Keep the patient CSV and any PBIX/PBIP file containing imported patient records in an access-controlled location. Do not commit them to this public repository.
