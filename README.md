# Singapore Higher Education ROI Analysis

[![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-2.x-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![NumPy](https://img.shields.io/badge/NumPy-1.x-013243?logo=numpy&logoColor=white)](https://numpy.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-3.x-11557c)](https://matplotlib.org/)
[![Seaborn](https://img.shields.io/badge/Seaborn-0.13-4C72B0)](https://seaborn.pydata.org/)

A data analysis project that investigates the Return on Investment (ROI) of higher education in Singapore by integrating **Graduate Employment Survey (GES)** data, **university enrollment statistics**, and **national income benchmarks**. The analysis covers enrollment supply trends, salary distributions across institutions, top-paying degree trajectories, and the correlation between employment rates and salary outcomes across a 12-year period (2013–2024).

## 📊 Analysis Pipeline

```mermaid
graph TD
    subgraph Data Ingestion
        D1[(Graduate Employment Survey<br/>1,401 records, 12 features)] --> D2[Pandas read_csv]
        D3[(University Intake & Enrolment<br/>588 records, 6 features)] --> D2
        D4[(National Income by Occupation<br/>Wide format, 21 years)] --> D2
    end

    subgraph Preprocessing
        D2 --> P1[Coerce 'na' strings → NaN<br/>pd.to_numeric]
        P1 --> P2[Drop missing salary rows<br/>1,302 clean records]
        P2 --> P3[Standardize degree names<br/>Normalize Law/Medicine variants]
        D2 --> P4[Filter MF aggregate rows<br/>Strip course name whitespace]
        D2 --> P5[Reshape Wide → Long<br/>pd.melt by Year]
        P5 --> P6[Split Occupation from Sex<br/>str.rsplit]
    end

    subgraph Visualization & Analysis
        P3 --> V1[Line Chart: Enrollment Trends<br/>Top 4 Course Clusters]
        P3 --> V2[Boxplot: Salary Distribution<br/>by University]
        P3 --> V3[Line Chart: Top-Paying<br/>Degree Trajectories]
        P3 --> V4[Overlay: Graduate Salary<br/>vs National Benchmarks]
        P6 --> V4
        P3 --> V5[Heatmap: Employment–Salary<br/>Pearson Correlation]
    end

    subgraph Key Findings
        V1 --> F1([IT enrollment grew 232%<br/>2013–2024])
        V2 --> F2([SMU widest IQR<br/>SUTD highest median])
        V3 --> F3([Law leads consistently<br/>40% recovery post-COVID])
        V4 --> F4([Graduates start below<br/>Professional median])
        V5 --> F5([Employment and salary<br/>may be independent factors])
    end

    style D1 fill:#f96,stroke:#333,stroke-width:2px,color:#000
    style D3 fill:#f96,stroke:#333,stroke-width:2px,color:#000
    style D4 fill:#f96,stroke:#333,stroke-width:2px,color:#000
    style F1 fill:#9f9,stroke:#333,stroke-width:2px,color:#000
    style F2 fill:#9f9,stroke:#333,stroke-width:2px,color:#000
    style F3 fill:#9f9,stroke:#333,stroke-width:2px,color:#000
    style F4 fill:#9f9,stroke:#333,stroke-width:2px,color:#000
    style F5 fill:#9f9,stroke:#333,stroke-width:2px,color:#000
```

## 📖 Project Overview

The Singapore higher education system produces tens of thousands of graduates annually. This project quantifies the financial return of a university degree by integrating three public datasets to answer four core questions:

1. **Which fields are growing fastest?** Enrollment supply trends reveal whether certain sectors risk graduate oversupply.
2. **How do outcomes vary by institution?** Salary distributions expose the range, not just the median, of graduate outcomes.
3. **How do starting salaries compare to the national benchmark?** Overlaying graduate pay against mid-career Professional income quantifies the entry-level gap.
4. **Do employment rates predict salary levels?** Correlation analysis tests whether employability and earning power are linked or independent.

## 🛠️ Methodology

### Data Preprocessing

1. **GES Cleaning:** Non-numeric `'na'` markers coerced to `NaN` via `pd.to_numeric(errors='coerce')`. Rows with missing `gross_monthly_median` dropped. Degree names standardized by removing special characters and normalizing programme name variants.
2. **Intake Filtering:** Aggregate `MF` (Multi-Sex) rows selected. Course name strings stripped of trailing whitespace.
3. **Income Restructuring:** Wide-format data (years as columns) reshaped to long format using `pd.melt()`. Occupation and sex labels separated from the combined `DataSeries` column via `str.rsplit()`.

### Visualization Approach

| Chart                                     | Type             | Purpose                                                                                  |
| :---------------------------------------- | :--------------- | :--------------------------------------------------------------------------------------- |
| **Enrollment Trends**                     | Multi-line chart | Track enrollment growth across the top 4 course clusters (2013–2024)                     |
| **Salary Distribution by University**     | Boxplot          | Compare median, IQR, and outliers across NUS, NTU, SMU, SIT, SUTD, SUSS                  |
| **Top-Paying Degree Trajectories**        | Multi-line chart | Track salary trends for degrees with ≥5 years of consistent data                         |
| **Graduate Salary vs National Benchmark** | Overlay chart    | Compare graduate starting salaries against Professional median and all-occupation median |
| **Employment–Salary Correlation**         | Heatmap          | Quantify Pearson correlation between employment rates and salary percentile metrics      |

## 🧠 Key Findings

- **Supply-Side Growth:** Information Technology enrollment grew by approximately **232%** between 2013 and 2024, the fastest growth rate among major course clusters. This rapid expansion raises the question of whether the market can sustain current salary levels as graduate supply increases.
- **Institutional Variance:** SMU exhibits the widest salary spread (IQR), while SUSS shows the narrowest. SUTD maintains a notably higher median, reflecting demand for its design-engineering specialization.
- **Top-Paying Programmes:** Law, Business Analytics, and Information Systems (Cum Laude) consistently command the highest median starting salaries. Law graduates recovered rapidly from the COVID-19 dip (~40% increase from 2020 to 2023).
- **National Benchmarking:** Fresh graduate starting salaries sit below the national Professional median, confirming a measurable income gap between entry-level and mid-career Professional earnings. However, graduates start significantly above the all-occupation national median.
- **Employment–Salary Dynamics:** The correlation analysis provides evidence on whether employability and earning potential should be treated as linked or independent factors in programme evaluation.

## ⚙️ Backend Integration Potential

This analysis pipeline is structured for integration into a backend data service:

- **Automated Data Ingestion:** The CSV-based pipeline can be extended to pull live data from the [data.gov.sg](https://data.gov.sg/) API, feeding into a scheduled ETL process.
- **REST API for Analytics:** The aggregation and benchmarking logic can be wrapped in a FastAPI/Flask endpoint, serving real-time ROI analytics to frontend dashboards or mobile applications.
- **Predictive Extension:** The cleaned, structured data provides a foundation for integrating time-series forecasting models (e.g., ARIMA, Prophet) to project future salary trajectories.

## 📊 Datasets

### Graduate Employment Survey (GES)

Source: [data.gov.sg](https://data.gov.sg/dataset/graduate-employment-survey-ntu-nus-sit-smu-suss-sutd)

- **1,401 records** with **12 columns** (1,302 after cleaning)
- Covers graduates from 2013–2024

| Column                      | Type  | Description                        |
| :-------------------------- | :---- | :--------------------------------- |
| `year`                      | int   | Survey year                        |
| `university`                | str   | Institution name                   |
| `degree`                    | str   | Programme name                     |
| `employment_rate_overall`   | float | Overall employment rate (%)        |
| `employment_rate_ft_perm`   | float | Full-time permanent employment (%) |
| `gross_monthly_median`      | float | Median gross monthly salary (S$)   |
| `gross_mthly_25_percentile` | float | 25th percentile salary (S$)        |
| `gross_mthly_75_percentile` | float | 75th percentile salary (S$)        |

### University Intake, Enrolment, and Graduates

Source: [data.gov.sg](https://data.gov.sg/dataset/universities-intake-enrolment-and-graduates-by-course)

- **588 records** with **6 columns**
- Covers 2005–2024 (filtered to 2013+ for analysis)

| Column      | Type | Description            |
| :---------- | :--- | :--------------------- |
| `year`      | int  | Academic year          |
| `sex`       | str  | MF / M / F             |
| `course`    | str  | Course cluster name    |
| `intake`    | int  | Annual intake count    |
| `enrolment` | int  | Total enrollment count |
| `graduates` | int  | Annual graduate count  |

### Median Gross Monthly Income by Occupation

Source: [data.gov.sg](https://data.gov.sg/datasets/d_8f024ddf2553d81ee00ede55b1d9b0ff/view)

- **Wide format** with years as columns (2001–2023)
- Occupation categories include Professionals, Managers, Technicians, etc.

## 🚀 Requirements

```bash
pip install pandas numpy matplotlib seaborn
```

## 📂 Repository Structure

```
singapore-education-roi/
├── singapore_education_roi.ipynb                           # Analysis notebook
├── GraduateEmploymentSurveyNTUNUSSITSMUSUSSSUTD.csv        # GES data
├── IntakeEnrolmentandGraduatesofUniversitiesbyCourse.csv   # Intake data
└── MedianGrossMonthlyIncome...Annual.csv                   # National income data
```

---

_Developed by Adita Putri Puspaningrum._
