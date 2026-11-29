# Who Benefits from AI? Heterogeneous Effects of AI Tool Adoption on Developer Job Satisfaction

Master's thesis — MSc Business Analytics, Nova SBE

---

## Overview

This thesis estimates the causal effect of AI tool adoption on software developer job satisfaction
using the 2025 and 2026 Stack Overflow Developer Surveys.
The main estimator is Partially Linear Regression via Double/Debiased Machine Learning (DML/PLR),
with LightGBM nuisance models cross-fitted in 5 folds.
Heterogeneous effects (GATEs) are estimated via OLS on cross-fitted residuals and
via Causal Forests.
Robustness is assessed with AIPW, DoubleML IRM, common-support trimming, and
a predetermined-covariates specification.

---

## Data

**Stack Overflow Developer Survey 2025**
- Download: <https://survey.stackoverflow.co/> → "2025 Developer Survey"
- Files needed: `survey_results_public.csv`, `survey_results_schema.csv`
- Place under: `data/raw/`

**Stack Overflow Developer Survey 2026**
- Download: <https://survey.stackoverflow.co/> → "2026 Developer Survey"
- Files needed: `survey_results_public.csv`, `survey_results_schema.csv`
- Place under: `data/raw/2026/`

Raw data files are excluded from version control (see `.gitignore`).

---

## Environment setup

Requires **Python 3.13**. Install all dependencies with pinned versions:

```bash
pip install -r requirements.txt
```

---

## Run order

Notebooks must be executed in order. Each notebook reads outputs produced by earlier ones.

| Step | Notebook | Description |
|------|----------|-------------|
| 1 | `02-data-cleaning.ipynb` | Clean 2025 survey → `data/processed/analysis.parquet` |
| 2 | `03-modeling.ipynb` | DML/PLR, Causal Forest, heterogeneity (2025) |
| 3 | `04-data-cleaning-2026.ipynb` | Clean 2026 survey → `data/processed/analysis_2026.parquet` |
| 4 | `05-modeling-2026.ipynb` | DML/PLR, Causal Forest, heterogeneity (2026); year comparison |
| 5 | `06-revision-checks.ipynb` | Full robustness suite: AIPW decomposition, band tests, trimming, pre-spec |

> Notebook `01-data-exploration.ipynb` is exploratory only and does not need to be run.

---

## Thesis output map

| Thesis item | Produced by |
|-------------|-------------|
| Table 1 (sample characteristics) | `02-data-cleaning.ipynb` |
| Table A1 (sample / PS diagnostics) | `02-data-cleaning.ipynb` / `03-modeling.ipynb` |
| Table A4 (nuisance model fit) | `03-modeling.ipynb` |
| Table A5 (moderation / sensitivity) | `03-modeling.ipynb` |
| Table 2, Table A2 (ATE robustness, AIPW decomposition) | `06-revision-checks.ipynb` — Section A |
| Table 3, Table A3 (heterogeneous effects by experience) | `06-revision-checks.ipynb` — Section B |
| Table 4 (2025 vs 2026 comparison) | `05-modeling-2026.ipynb` (cells 42–43) + `06-revision-checks.ipynb` — Section E |
| Table A6 (trimming & pre-spec robustness) | `06-revision-checks.ipynb` — Sections C & D |
| Figure 1 (four-band GATE 2025 vs 2026) | `05-modeling-2026.ipynb` → `results/figures/thesis_figure1_gate_2025_2026.png` |
| Figure A1 (PS overlap histograms) | `05-modeling-2026.ipynb` → `results/figures/appendix_figureA1_overlap_2025_2026.png` |

---

## Key modelling choices (do not change)

- **Estimator**: PLR via DML; `KFold(n_splits=5, shuffle=True, random_state=42)`
- **Nuisance models**: `LGBMRegressor` / `LGBMClassifier`; params `n_estimators=400, learning_rate=0.05, num_leaves=63, colsample_bytree=0.8, subsample=0.8`; `random_state=42` everywhere
- **Outcome**: `JobSat` (0–10 scale); effects reported in points
- **Treatment**: `treated` (1 = current AI tool adopter)
- **Experience bands**: 3-band `[0–2, 3–20, 21+]`; 4-band `[0–2, 3–5, 6–20, 21+]` years

---

## Repository structure

```
.
├── data/
│   ├── raw/              # Survey CSVs — not committed (see above)
│   └── processed/        # Cleaned parquets and cached CATEs — not committed
├── notebooks/            # Analysis notebooks (run in order: 02→03→04→05→06)
├── results/
│   ├── figures/          # Generated plots (year-suffixed: _2025, _2026)
│   └── tables/
│       └── revision/     # CSV outputs from notebook 06
├── requirements.txt
└── README.md
```

---

## Author

Sivert Ivarhus — MSc Business Analytics, Nova SBE
