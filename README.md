# 📊 Employee Absenteeism Analysis | Mega Supermart

**Turning HR data into actionable workforce insights through Python, statistical analysis and data visualisation.**

## 🎯 Project Overview

This project analyses 1,200 employee records to investigate absenteeism patterns, compare workforce segments and identify factors associated with employee absence.

The objective is to translate data-driven findings into practical recommendations for workforce planning and HR decision-making.

## 📊 Key Findings

- **Workforce coverage:** 1,200 employees, including 1,198 valid absence records.
- **Overall absenteeism:** 2.52% weighted absence rate, calculated using total absent hours divided by scheduled hours for valid records.
- **Employment type:** Part-time employees recorded a higher mean absence rate (3.94%) than full-time employees (2.23%).
- **Departmental patterns:** Customer Service recorded the highest weighted absence rate (3.38%).
- **Statistical evidence:** Welch's t-test identified a significant difference between employment groups (p < 0.001; Cohen's d = 0.447).
- **Correlation analysis:** Age and length of service showed very weak relationships with absence rates.

**Methodological note:** Mean employee absence rates and weighted absence rates are different measures. Two records with missing absence data were excluded from absence-rate calculations. Statistical associations do not establish causation.

### Absenteeism by Employment Type

Part-time employees recorded a higher weighted absence rate than full-time employees.

| Employment Type | Employee Records | Weighted Absence Rate |
|---|---:|---:|
| Full-time | 863 | 2.22% |
| Part-time | 337 | 3.75% |
| **Total** | **1,200** | — |

**Data note:** The dataset contains 1,200 employee records, of which 1,198 were valid for the absence analysis.

The weighted absence rate was calculated as total absence hours divided by total scheduled working hours for each employment group.

The difference in weighted absence rates indicates higher recorded absenteeism among part-time employees. This finding should be interpreted alongside the statistical test results and operational context.

## 📊 Data Visualisations

**1. Average Absence Rate by Department and Employment Type**

![Absence Rate Comparison](visuals/01_absence_rate_by_department_employment_type.png)

**2. Distribution of Absence Hours by Department**

![Absence Hours Distribution](visuals/02_absence_hours_distribution_by_department.png)

**3. Employee Absenteeism Correlation Heatmap**

![Correlation Heatmap](visuals/03_employee_absenteeism_correlation_heatmap.png)

**4. Length of Service vs. Absence Rate**

![Length of Service Analysis](visuals/04_length_of_service_vs_absence_rate.png)

## 🧪 Methodology & Tools

| Area | Techniques |
|---|---|
| Data preparation | Cleaning and validation |
| Exploratory analysis | Group comparisons and descriptive statistics |
| Statistical analysis | Welch's t-test, correlation and hypothesis testing |
| Outlier detection | Interquartile Range (IQR) |
| Visualisation | Matplotlib and Seaborn |

**Technology:** Python · Pandas · NumPy · SciPy · Matplotlib · Seaborn · Jupyter Notebook

## 💡 Business Recommendations

- Prioritise attendance monitoring in departments with higher absence rates.
- Investigate differences in employment-type absence patterns.
- Use statistical evidence to support workforce planning.
- Strengthen HR reporting and ongoing absence monitoring.

## 📂 Repository Structure

```text
employee-absenteeism-analysis/
├── data/
├── notebooks/
├── reports/
├── visuals/
│   ├── 01_absence_rate_by_department_employment_type.png
│   ├── 02_absence_hours_distribution_by_department.png
│   ├── 03_employee_absenteeism_correlation_heatmap.png
│   └── 04_length_of_service_vs_absence_rate.png
├── .gitignore
├── LICENSE
└── README.md
```

## 🚀 Explore the Project

- 📓 [Jupyter Notebook](notebooks/employee_absenteeism_eda.ipynb)
- 📄 [PDF Analysis Report](reports/Mega_Supermart_Employee_Absenteeism_EDA.pdf)
- 📊 [Four Data Visualisations](visuals/)
- 📁 [HR Dataset](data/Mega_Supermart_HR_Dataset.xlsx)

---
## Reproducibility

This project includes a reproducibility guide covering the project requirements, Python environment setup, dependencies, notebook execution, analytical methodology and validation procedures.

For detailed instructions, see the [Reproduction Guide](docs/reproduce.md).

**Skills Demonstrated:** Python | HR Analytics | Exploratory Data Analysis | Statistical Testing | Data Visualisation | Business Intelligence

*Note: Correlation does not imply causation. Statistical findings should be interpreted in the context of the dataset.*
