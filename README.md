# COM242ML - Uncovering Pedagogical Strengths and Skill Gaps in Online Teacher Evaluations

Unsupervised machine learning on **1,000 session-level online teaching evaluations** (50 teachers, 20 sessions each, seven 1-10 instructional metrics). The planned pipeline row-centers and z-scores the metrics, uses PCA to describe the structure, then compares **K-Means** and **HDBSCAN** to build teaching profiles: strengths, gaps, and stable styles.

> **Final deadline:** Monday, February 1, 2027.

## Current status

- **Done:** preprocessing notebook (`notebooks/01_preprocessing.ipynb`), cleaned dataset (`data/processed/data_clean.csv`), preprocessing summary (`data/processed/preprocessing_summary.json`), data dictionary (`docs/data_dictionary.md`), and week 1 stand-up notes (`docs/standup-week1.md`).
- **Planned / not yet added:** `notebooks/02_eda_pca.ipynb` (EDA + PCA), `notebooks/03_clustering.ipynb` (K-Means vs HDBSCAN), the Streamlit app in `dashboard/`, and the final report/slides in `reports/`. Both `dashboard/` and `reports/` currently contain only `.gitkeep`.

No accounts, API keys, or environment variables are needed. Everything runs locally with Python.

## Team and roles

| Member | Role | Tasks |
|---|---|---|
| **Bench Culubong** | Lead / data engineering | GitHub repo + board setup, preprocessing (row-centering, z-score), submission checklist, final review & submission |
| **John Senita** | Exploratory analysis | Distributions, correlation heatmap, PCA scree plot and loadings |
| **Jonald Rodulfo** | Clustering | K-Means k-selection, HDBSCAN tuning, `cluster_labels.csv` |
| **Leona Charlize De Chavez** | Literature, profiling, writing | Literature synthesis + limitations, model comparison & cluster profiles across all 9 metrics, final report |
| **Jhon Roy Gamboa** | Delivery | Streamlit dashboard (public URL), slide deck + dry run |

## Repository structure

```text
data/
  raw/Teaching_Evaluation_Dataset_with_Target.csv   (1,000 sessions, 14 columns)
  processed/data_clean.csv                          (1,000 x 26)
  processed/preprocessing_summary.json
notebooks/
  01_preprocessing.ipynb     row-centering, z-score, leakage guard
docs/
  data_dictionary.md         column definitions and summary statistics
  standup-week1.md           week 1 decisions, status, and action items
dashboard/                   placeholder (.gitkeep); Streamlit app not yet added
reports/                     placeholder (.gitkeep); final report/slides not yet added
```

The planned notebooks `02_eda_pca.ipynb` and `03_clustering.ipynb` do not exist in the repository yet.

## Data

| Item | Value |
|---|---|
| Source | Public *College Chinese Teaching Evaluation Dataset* (Kaggle, `ziya07`) |
| Sessions | 1,000 |
| Teachers | 50 (20 sessions each) |
| Date range | 2024-01-08 to 2024-05-20 |
| Metrics | 7 instructional scores, 1-10 |
| Raw columns | 14 |
| Clean columns | 26 |
| Missing values | 0 |
| Duplicate rows | 0 |

See [`docs/data_dictionary.md`](docs/data_dictionary.md) for every column.

The 26 columns in `data/processed/data_clean.csv` are:

- Identifiers/metadata (not model inputs): `Teacher_ID`, `Session_Date`, `Temporal_Session_Index`.
- Raw instructional metrics: `Delivery_Effectiveness`, `Linguistic_Clarity`, `Student_Interaction`, `Student_Engagement`, `Classroom_Management`, `Teaching_Material_Quality`, `Innovation_in_Teaching`.
- Row-centered metrics (`*_centered`, 7 columns): each raw metric minus that session's mean across the seven metrics.
- Model inputs (`z_*`, 7 columns): standardized row-centered metrics (mean 0, SD 1 across the 1,000 sessions).
- Descriptive/evaluation only: `Overall_Student_Feedback`, `Teaching_Quality_Class` (Low 363, Medium 632, High 5).

Columns dropped from the raw file: `Teaching_Quality_Score` (target derived from metrics, leakage risk) and `Session_Duration_Minutes` (not a quality measure).

## Key modelling decisions

1. **Seven instructional metrics only.** `Overall_Student_Feedback` is excluded from every model input and used only to describe clusters afterwards.
2. **Row-center, then z-score.** Each session is centered on its own 7-metric mean (shape, not leniency), then each metric is standardized (mean 0, SD 1).
3. **No leakage.** `Teaching_Quality_Score` and `Teaching_Quality_Class` never enter the model; the given Low/Medium/High label is used only to check agreement (ARI) after clustering.
4. **Sessions are not teachers.** Results describe evaluation sessions; teacher-level statements are aggregates.

## Running the preprocessing

Requirements: Python 3 with `pandas`, `numpy`, `scikit-learn`, and Jupyter/nbconvert.

```bash
pip install pandas numpy scikit-learn jupyter
cd notebooks
jupyter nbconvert --to notebook --execute 01_preprocessing.ipynb --inplace
```

The notebook reads and writes relative paths (`../data/...`), so run it from the `notebooks` directory. You can also open it in Jupyter or VS Code and run all cells from that working directory.

Outputs:

- `data/processed/data_clean.csv` (1,000 rows x 26 columns)
- `data/processed/preprocessing_summary.json` (row/teacher counts, raw metric stats, centered stats, model input list, excluded columns)

## Limitations

- Unknown provenance and sampling method for the public dataset.
- Single subject area (College Chinese teaching), so no generalisation claims.
- Sessions are not teachers; profiles are tendencies, not fixed labels.

## Schedule

| Milestone | Owner | Due |
|---|---|---|
| Repo + board + weekly coordination | Bench | Fri, Dec 11, 2026 |
| Literature review + limitations section | Leona | Fri, Dec 18, 2026 |
| Data cleaning (row-center, z-score, dictionary) | Bench | Fri, Dec 18, 2026 |
| EDA + PCA | John | Fri, Jan 8, 2027 |
| Clustering (K-Means vs HDBSCAN) | Jonald | Fri, Jan 15, 2027 |
| Model comparison + cluster profiles | Leona | Fri, Jan 22, 2027 |
| Submission checklist | Bench | Mon, Jan 25, 2027 |
| Final report | Leona | Wed, Jan 27, 2027 |
| Streamlit dashboard | Jhon Roy | Thu, Jan 28, 2027 |
| Slides + dry run | Jhon Roy | Fri, Jan 29, 2027 |
| Final review & submission | Bench | Mon, Feb 1, 2027 |
