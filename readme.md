# Motor Insurance Portfolio Analysis | Python & Tableau

## 1. Business Scenario

**Project Period:** September 2–4, 2026

This project focuses on analyzing a motor insurance portfolio to provide management with a clear understanding of its claims experience and portfolio characteristics.

The main objective is to identify:

- Which customer and vehicle segments generate the highest number of claims.
- Which segments have the highest claim costs.
- How claim frequency and claim severity vary across different portfolio segments.
- Which patterns and trends should be monitored in future reporting periods.

The project follows a **descriptive analytics and Business Intelligence (BI)** approach. It aims to support business discussions and management decision-making through data analysis and an executive Tableau dashboard.

**Important analytical consideration:**

A segment with a high number of claims should not automatically be considered high-risk. Claim counts must be interpreted in the context of exposure and portfolio size to ensure meaningful comparisons.

## 2. Dataset Description

This project uses the publicly available **French Motor Third-Party Liability (freMTPL2)** dataset from CASdatasets.

The dataset contains information on 677,991 motor insurance policies, primarily observed during the 2011–2013 period.

It consists of two main tables:

- **freMTPL2freq:** Contains policy-level information, including vehicle and driver characteristics, exposure periods, and claim counts.
- **freMTPL2sev:** Contains individual claim records and their corresponding claim amounts, linked to the frequency dataset through policy ID.

The data originate from an unknown private insurance company.

**Official Documentation:**
- [freMTPL2 Dataset Documentation](https://dutangc.github.io/CASdatasets/reference/freMTPL.html)
- [CASdatasets Package Index](https://dutangc.github.io/CASdatasets/reference/index.html)

## 3. Key Insurance Metrics

The analysis focuses on the following core insurance KPIs:

| KPI | Description |
|---|---|
| Claim Frequency | Number of claims relative to exposure |
| Claim Severity | Average cost per claim |
| Total Claim Cost | Sum of all claim amounts |
| Total Exposure | Total insured exposure period |
| Policy Count | Number of insurance policies |

**Important Note:**

The freMTPL2 dataset does not contain written premium information. Therefore, Loss Ratio cannot be calculated from this dataset.

Instead, claim frequency, claim severity, and total claim cost are used as the primary insurance performance indicators.

## 4. Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib / Seaborn
- Tableau

## 5. Project Deliverables

- Data cleaning and preparation using Python.
- Exploratory Data Analysis (EDA).
- Portfolio segmentation and claims analysis.
- Calculation of key insurance KPIs.
- Executive Tableau dashboard for portfolio monitoring and business insights.


| Column | Meaning |
|---|---|
| IDpol |  policy ID |
| ClaimNb | number of claims during exposure |
| Exposure | exposure period in years |
| VehPower | vehicle power |
| VehAge | vehicle age |
| DrivAge | driver age |
| BonusMalus | bonus/malus score |
| VehBrand | vehicle-brand category |
| VehGas | fuel type|
| Area | density category from rural to urban |
| Density | population density |
| Region | policy region |
| ClaimAmount | claim cost in the severity table |

### Dataset

https://www.kaggle.com/datasets/karansarpal/fremtpl2-french-motor-tpl-insurance-claims
