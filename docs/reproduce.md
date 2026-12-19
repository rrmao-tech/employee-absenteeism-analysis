# Reproduction Guide – Employee Absenteeism Analysis

This guide explains how to reproduce the Employee Absenteeism Analytics project using the source data, Python notebook and dependencies provided or referenced in this repository.

## 1. Project Requirements

**Notebook:** `notebooks/employee_absenteeism_eda.ipynb`

**Required inputs:**
- Project dataset, as documented in `data/README.md`.
- Python 3 environment.
- Jupyter Notebook or JupyterLab.
- Dependencies listed in `requirements.txt`.

**Technology stack:** Python, Pandas, NumPy, Matplotlib, Seaborn and SciPy.

Refer to the original environment for exact software and package versions.

## 2. Setup and Execution

Clone the repository:

```bash
git clone https://github.com/rrmao-tech/employee-absenteeism-analysis.git

cd employee-absenteeism-analysis
```

Create and activate a virtual environment:

```bash
python -m venv .venv
```

Windows:

```bash
.venv\Scripts\Activate.ps1
```

macOS / Linux:

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
python -m pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open `notebooks/employee_absenteeism_eda.ipynb` and execute all cells sequentially, from beginning to end.

Ensure the dataset paths point to the correct files in the `data/` directory.

## 3. Analytical Methodology

The analysis includes:

- Data cleaning and missing-value assessment.
- Descriptive statistics and exploratory data analysis.
- Absenteeism comparisons by employment type and department.
- Pearson and Spearman correlation analysis.
- IQR-based outlier detection.
- Welch's independent-samples t-test.
- Chi-square testing and Cramér's V.

Statistical findings are interpreted in terms of both significance and practical relevance. Correlation is not interpreted as causation.

## 4. Expected Results and Validation

The published analysis reports the following reference figures:

| Indicator | Published Result |
|---|---:|
| Total employees | 1,200 |
| Valid absence-rate records | 1,198 |
| Weighted absence rate | 2.52% |
| Full-time mean absence rate | 2.23% |
| Part-time mean absence rate | 3.94% |
| Highest departmental absence rate | 3.38% |
| High-absence outliers | 63 |

Welch's t-test also indicates a statistically significant difference between full-time and part-time employee mean absence rates (p < 0.001).

Reviewers should independently verify these results against the source data and notebook, paying particular attention to missing values, weighted-rate calculations, statistical assumptions and rounding.

Compare the regenerated outputs with:

- `visuals/` – analytical charts.
- `reports/Mega_Supermart_Employee_Absenteeism_EDA.pdf` – final analytical report.
- `README.md` – project overview and key findings.

## 5. Reproduction Checklist

- [ ] Obtain the repository and required dataset.
- [ ] Set up Python and install dependencies.
- [ ] Execute the notebook without errors.
- [ ] Recalculate and verify the published control totals.
- [ ] Check statistical results and visualisations.
- [ ] Reconcile notebook outputs with the PDF report and README.

For independent verification, a reviewer should use a fresh repository copy and record the execution date, operating system, Python and package versions, execution status and any discrepancies.

## 6. Limitations

The analysis identifies workforce absenteeism patterns and statistical associations within the available dataset. Findings should not be interpreted as proof of causation or individual employee behaviour.

---

**Project:** Employee Absenteeism Analytics | Mega Supermart  
**Author:** Rainee (Ruirui) Mao  
**Repository:** https://github.com/rrmao-tech/employee-absenteeism-analysis
