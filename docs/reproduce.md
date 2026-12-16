 Reproducing the Employee Absenteeism Analysis

This guide describes how to inspect and rerun the analysis in this repository. It is based on the files currently published in the repository. Software versions and any environment-specific settings should be recorded from the original working environment before this guide is treated as a fully locked reproduction specification.

## 1. Project contents

The repository currently contains:

- `data/` — project input data.
- `notebooks/` — Jupyter analysis notebook(s).
- `reports/` — published report output.
- `README.md` — project overview, methodology and published findings.

Before running the analysis, open `notebooks/` and identify the principal notebook. Use the notebook filename as published; do not rename it unless all README and report links are updated.

## 2. Required inputs

1. A fresh clone or download of this repository.
2. The input dataset(s) required by the notebook, from `data/`.
3. A Python environment with Jupyter Notebook or JupyterLab.
4. The Python packages imported by the notebook.

**Data access:** Use only data files that are included in the repository or that the repository explicitly identifies as publicly available. If any source data is not committed, document its original source, filename, access conditions and expected location here before asking another reviewer to run the notebook. Do not upload confidential or restricted data.

## 3. Tools and versions

The published README identifies the following analysis stack:

- Python
- Jupyter Notebook
- pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy

The exact Python and package versions are not specified in the current repository documentation. Record the versions from the environment used for the final analysis before claiming exact environment reproduction.

Example version-capture commands (run in the project environment):

```bash
python --version
python -m pip show pandas numpy matplotlib seaborn scipy notebook jupyterlab
```

Do not install packages that the notebook does not use. If a `requirements.txt` file is added, generate it from the verified project environment and review it before committing.

## 4. Setup

From the repository root:

```bash
python -m venv .venv
```

Activate the environment:

```bash
# Windows PowerShell
.venv\Scripts\Activate.ps1

# macOS / Linux
source .venv/bin/activate
```

Install only the dependencies confirmed by the notebook imports. For example, if a verified `requirements.txt` is present:

```bash
python -m pip install -r requirements.txt
```

If no dependency file is present, install the verified packages individually and record the exact versions used.

## 5. Run order

1. Clone or download the repository.
2. Confirm the input files are present in `data/`.
3. Open the principal notebook in `notebooks/`.
4. Check any file paths in the notebook. If the working directory differs, update paths to point to the repository's `data/` directory; do not alter the analytical logic.
5. Run the notebook from the first cell to the last cell in order.
6. Confirm that all cells complete without errors.
7. Compare the regenerated tables and charts with the published report in `reports/` and the summary in `README.md`.

Example:

```bash
jupyter notebook
```

## 6. Analytical checks and control totals

The current README reports:

| Check | Published README value |
|---|---:|
| Total employees | 1,200 |
| Valid absence-rate records | 1,198 |
| Weighted absence rate | 2.52% |
| Full-time mean absence rate | 2.23% |
| Part-time mean absence rate | 3.94% |
| Highest departmental absence rate | 3.38% |

It also reports a statistically significant difference between full-time and part-time employee mean absence rates using Welch's t-test (`p < 0.001`).

**Reconciliation required:** Before treating these figures as final control totals, compare them with the final notebook outputs and PDF/report tables. In particular, confirm the weighted absence-rate definition, numerator, denominator, missing-record treatment and rounding. If the notebook or report produces a different result, correct the source of truth and update the README and report consistently.

## 7. Validation checklist

- [ ] The expected input files are present and readable.
- [ ] The notebook runs from top to bottom in a clean environment.
- [ ] The employee count and valid-record count match the final analysis.
- [ ] Absence-rate calculations use the documented numerator and denominator.
- [ ] Full-time and part-time group results match the final notebook.
- [ ] Welch's t-test result and interpretation match the final notebook.
- [ ] Tables and charts agree with the published report.
- [ ] Any exclusions, missing values and outlier rules are documented.

## 8. Reproduction status

A reviewer should record the date, operating system, Python version, package versions, notebook filename, whether the notebook ran successfully, and any differences from the published report.

Do not describe the project as independently reproduced until another person has followed these steps using a fresh copy and confirmed the control totals.

