# COM242ML - Uncovering Pedagogical Strengths and Skill Gaps in Online Teacher Evaluations

Unsupervised machine learning on **1,000 session-level online teaching evaluations** (50 teachers, 20 sessions each, seven 1-10 instructional metrics). The planned pipeline row-centers and z-scores the metrics, uses PCA to describe the structure, then compares **K-Means** and **HDBSCAN** to build teaching profiles: strengths, gaps, and stable styles.

> **Final deadline:** Monday, February 1, 2027.

## Current status

- **Done:** preprocessing notebook (`notebooks/01_preprocessing.ipynb`), cleaned dataset (`data/processed/data_clean.csv`), preprocessing summary (`data/processed/preprocessing_summary.json`), data dictionary (`docs/data_dictionary.md`), and week 1 stand-up notes (`docs/standup-week1.md`).
- **Planned / not yet added:** `notebooks/02_eda_pca.ipynb` (EDA + PCA → `data/processed/pca_scores.csv`, `data/processed/pca_loadings.csv`), `notebooks/03_clustering.ipynb` (K-Means vs HDBSCAN → `models/`), the Streamlit app in `dashboard/` (including a **Teacher Report** tab), and the final report/slides in `reports/`. `dashboard/` and `reports/` currently contain only `.gitkeep`, and `models/` does not exist yet.
- **Teacher lookup:** the dataset only contains `Teacher_ID` 1–50 (no names). A roster (`data/teacher_roster.csv`, columns `Teacher_ID,Name`) will map IDs to display names so the dashboard can look up a teacher by name and show their OTE (online teaching evaluation) results and teaching profile as a **Teaching Profile Report** (not a career prediction). Real names are shown on the public URL only if privacy is approved; otherwise the dashboard uses anonymous teacher labels.

No accounts, API keys, or environment variables are needed. Everything runs locally with Python.

## Team and roles

| Member | Role | Tasks |
|---|---|---|
| **Bench Culubong** | Lead / oversight | GitHub repo + board setup, preprocessing (row-centering, z-score), submission checklist, final review & submission (final checking only); oversees all tasks |
| **John Senita** | Exploratory analysis | Distributions, correlation heatmap, PCA scree plot and loadings, `pca_scores.csv` + `pca_loadings.csv` |
| **Jonald Rodulfo** | Clustering | K-Means k-selection, HDBSCAN tuning, bootstrap stability, `cluster_labels.csv`, `cluster_metrics.json`, `model_bundle.joblib` |
| **Leona Charlize De Chavez** | Literature, profiling, writing | Literature synthesis + limitations, model comparison, cluster profiles across all 9 metrics, teacher-level profiles (`teacher_profiles.csv`), final report |
| **Jhon Roy Gamboa** | Delivery | Streamlit dashboard (public URL) with Teacher Report tab (`teacher_roster.csv` lookup), teacher roster + privacy decision, slide deck + dry run |

Bench is assigned only to final checking — the submission checklist and final review & submission — and oversees all other tasks.

## Repository structure

```text
data/
  raw/Teaching_Evaluation_Dataset_with_Target.csv   (1,000 sessions, 14 columns)
  processed/data_clean.csv                          (1,000 x 26)
  processed/preprocessing_summary.json
  processed/pca_scores.csv, pca_loadings.csv        (planned - EDA + PCA export)
  teacher_roster.csv                                (planned - Teacher_ID,Name; privacy-gated)
models/                                             (planned - clustering + profiling artifacts)
  cluster_labels.csv, cluster_metrics.json, model_bundle.joblib
  cluster_profiles.csv, teacher_profiles.csv
notebooks/
  01_preprocessing.ipynb     row-centering, z-score, leakage guard
  02_eda_pca.ipynb           (planned) EDA + PCA
  03_clustering.ipynb        (planned) K-Means + HDBSCAN
docs/
  data_dictionary.md         column definitions and summary statistics
  standup-week1.md           week 1 decisions, status, and action items
dashboard/                   placeholder (.gitkeep); Streamlit app (incl. Teacher Report tab) not yet added
reports/                     placeholder (.gitkeep); final report/slides not yet added
```

The planned notebooks `02_eda_pca.ipynb` and `03_clustering.ipynb`, the `models/` folder, and `data/teacher_roster.csv` do not exist in the repository yet. `data/teacher_roster.csv` must not be committed or exposed publicly until the privacy decision is approved.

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

Columns dropped from the raw file: `Teaching_Quality_Score` (target derived from metrics, leakage risk) and `Session_Duration_Minutes` (not a quality measure). `Teaching_Quality_Score` is absent from `data_clean.csv`; the profiling step may read it from the raw file for descriptive summary tables only (never as a model input).

## Key modelling decisions

1. **Seven instructional metrics only.** `Overall_Student_Feedback` is excluded from every model input and used only to describe clusters afterwards.
2. **Row-center, then z-score.** Each session is centered on its own 7-metric mean (shape, not leniency), then each metric is standardized (mean 0, SD 1).
3. **No leakage.** `Teaching_Quality_Score` and `Teaching_Quality_Class` never enter the model; the given Low/Medium/High label is used only to check agreement (ARI) after clustering, and `Teaching_Quality_Score` / `Overall_Student_Feedback` appear only in descriptive tables.
4. **Sessions are not teachers.** Results describe evaluation sessions; teacher-level statements are aggregates (`models/teacher_profiles.csv`).
5. **Teaching Profile Report, not career prediction.** The teacher lookup shows a teacher's OTE results and teaching profile as a relative strengths/gaps report; the unsupervised model has no career outcome, so it cannot predict careers.
6. **Privacy gate on teacher names.** The public dashboard defaults to anonymous teacher labels; real names from `data/teacher_roster.csv` are shown only if privacy is approved.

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

All open tasks start **Tuesday, January 5, 2027** on ClickUp. Dates below match the ClickUp due dates.

| Milestone | Owner | Due |
|---|---|---|
| Repo + board + weekly coordination | Bench | Fri, Dec 11, 2026 |
| Data cleaning (row-center, z-score, dictionary) | Bench | Fri, Dec 18, 2026 |
| EDA + PCA (+ `pca_scores.csv`, `pca_loadings.csv`) | John | Fri, Jan 8, 2027 |
| Literature review + limitations section | Leona | Mon, Jan 11, 2027 |
| Clustering (K-Means vs HDBSCAN) + model bundle | Jonald | Fri, Jan 15, 2027 |
| Teacher roster + privacy decision (`data/teacher_roster.csv`) | Jhon Roy | Fri, Jan 15, 2027 |
| Model comparison + cluster profiles + teacher profiles | Leona | Fri, Jan 22, 2027 |
| Submission checklist + verify deliverables | Bench | Mon, Jan 25, 2027 |
| Final report | Leona | Wed, Jan 27, 2027 |
| Streamlit dashboard (incl. Teacher Report tab) | Jhon Roy | Thu, Jan 28, 2027 |
| Slides + dry run | Jhon Roy | Fri, Jan 29, 2027 |
| Final review & submission (internal due) | Bench | Sat, Jan 30, 2027 |
| **Final deadline** | Bench | **Mon, Feb 1, 2027** |
