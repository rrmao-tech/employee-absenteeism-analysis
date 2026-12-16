# 📊 Employee Absenteeism Analytics | Mega Supermart

**Turning workforce data into actionable HR insights through Python and statistical analysis.**

🐍 Python · 🐼 Pandas · 📈 Statistical Analysis · 📊 Data Visualisation · 📓 Jupyter Notebook

🔗 **[View GitHub Repository](https://github.com/rrmao-tech/employee-absenteeism-analysis)**

---

## 🎯 Business Problem

Which workforce segments experience higher absenteeism, and how can HR use data to improve workforce planning?

This project analyses Mega Supermart's 2025 employee dataset to identify absence patterns, compare workforce groups and develop evidence-based HR recommendations.

**Key discovery:** Part-time employees recorded a higher mean absence rate than full-time employees (3.94% vs. 2.23%), with a statistically significant difference (Welch's t-test, p < 0.001).

## 📈 Key Findings

| Performance Indicator | Result |
|---|---:|
| Employees analysed | 1,200 |
| Valid absence records | 1,198 |
| Weighted absence rate | 2.52% |
| Highest departmental rate | 3.38% |
| Part-time mean absence rate | 3.94% |
| Full-time mean absence rate | 2.23% |
| High-absence outliers | 63 |

### 🔍 Three Business Insights

**1. Departmental Differences**

Customer Service recorded the highest weighted absence rate (3.38%), approximately 2.36 times the Operations rate.

**2. Employment Type Matters**

Part-time employees had a higher mean absence rate than full-time employees. The difference was statistically significant (p < 0.001).

**3. Absenteeism Concentration**

Customer Service part-time, Sales part-time and Sales full-time accounted for 82.54% of identified high-absence cases.

## 🧪 Analytical Approach

- Data cleaning and quality validation
- Exploratory Data Analysis (EDA)
- Pearson and Spearman correlation analysis
- IQR outlier detection
- Welch's t-test and Chi-square testing
- Cramér's V association analysis
- Data visualisation and business interpretation

**Technology Stack:** Python · Pandas · NumPy · SciPy · Matplotlib · Seaborn · Jupyter Notebook

## 💡 Business Recommendations

- 🎯 **HR Management:** Review departmental attendance patterns, particularly Customer Service and Sales.
- 👥 **Workforce Planning:** Examine part-time scheduling and working arrangements.
- 🔎 **Targeted Review:** Investigate high-absence patterns appropriately and individually.
- 📈 **Performance Monitoring:** Establish regular workforce analytics reporting and attendance indicators.

*These are proposed actions, not implemented interventions or measured business improvements.*

## ⚠️ Limitations

- Analysis represents a 2025 workforce snapshot.
- Two records were excluded because of missing absence-rate data.
- Statistical associations do not establish causation.
- Outliers indicate potential areas for investigation, not employee misconduct.

## 📂 Repository Structure

```text
employee-absenteeism-analysis/
├── README.md
├── requirements.txt
├── notebooks/
│   └── employee_absenteeism_eda.ipynb
├── visuals/
│   ├── absenteeism_by_department.png
│   ├── absenteeism_by_employment_type.png
│   └── absenteeism_correlation.png
├── reports/
│   └── EDA_Report.pdf
└── data/
    └── README.md
```

## 🚀 Explore the Project

- 📓 [Jupyter Notebook – Exploratory Data Analysis](https://github.com/rrmao-tech/employee-absenteeism-analysis/blob/main/notebooks/employee_absenteeism_eda.ipynb)
- 📄 [PDF Analysis Report](https://github.com/rrmao-tech/employee-absenteeism-analysis/blob/main/reports/Mega_Supermart_Employee_Absenteeism_EDA.pdf)
- 📁 [HR Dataset](https://github.com/rrmao-tech/employee-absenteeism-analysis/blob/main/data/Mega_Supermart_HR_Dataset.xlsx)
- 📂 [Data Folder](https://github.com/rrmao-tech/employee-absenteeism-analysis/tree/main/data)
- 📂 [Complete Repository](https://github.com/rrmao-tech/employee-absenteeism-analysis)

## 💼 Skills Demonstrated

Python Analytics · HR Analytics · Statistical Testing · Data Quality · Data Visualisation · Business Intelligence · Business Analysis · Evidence-Based Decision Making

---

**Portfolio Project | HR Analytics | Data Analytics | Business Intelligence**

*Educational portfolio project. Findings represent observed patterns and statistical associations, not proven causal relationships. Only synthetic, anonymised or authorised data should be published.*
