# COM242ML — Uncovering Pedagogical Strengths and Skill Gaps in Online Teacher Evaluations

Unsupervised machine learning on **1,000 session-level online teaching evaluations** (50 teachers, 20 sessions each, seven 1–10 instructional metrics). We row-center and z-score the metrics, use PCA to describe the structure, then compare **K-Means** and **HDBSCAN** to build teaching profiles — strengths, gaps, and stable styles.

> **Final deadline:** Monday, February 1, 2027.

## Team and roles

| Member | Role | Tasks |
|---|---|---|
| **Bench Culubong** | Lead / data engineering | GitHub repo + board setup, preprocessing (row-centering, z-score), submission checklist, final review & submission |
| **John Senita** | Exploratory analysis | Distributions, correlation heatmap, PCA scree plot and loadings |
| **Jonald Rodulfo** | Clustering | K-Means k-selection, HDBSCAN tuning, `cluster_labels.csv` |
| **Leona Charlize De Chavez** | Literature, profiling, writing | Literature synthesis + limitations, model comparison & cluster profiles across all 9 metrics, final report |
| **Jhon Roy Gamboa** | Delivery | Streamlit dashboard (public URL), slide deck + dry run |

## Repository structure

```
data/
  raw/         Teaching_Evaluation_Dataset_with_Target.csv (1,000 sessions)
  processed/   data_clean.csv, preprocessing_summary.json
notebooks/
  01_preprocessing.ipynb     row-centering, z-score, leakage guard
  02_eda_pca.ipynb           EDA + PCA (John)
  03_clustering.ipynb        K-Means vs HDBSCAN (Jonald)
dashboard/     Streamlit app (Jhon Roy)
reports/       final report, slides
docs/          data dictionary, stand-up notes
```

## Key modelling decisions

1. **Seven instructional metrics only.** `Overall_Student_Feedback` is excluded from every model input and used only to describe clusters afterwards.
2. **Row-center, then z-score.** Each session is centered on its own 7-metric mean (shape, not leniency), then each metric is standardized (mean 0, SD 1).
3. **No leakage.** `Teaching_Quality_Score` and `Teaching_Quality_Class` never enter the model; the given Low/Medium/High label is used only to check agreement (ARI) after clustering.
4. **Sessions ≠ teachers.** Results describe evaluation sessions; teacher-level statements are aggregates.

## Data

| Item | Value |
|---|---|
| Sessions | 1,000 |
| Teachers | 50 (20 sessions each) |
| Date range | 2024-01-08 to 2024-05-20 |
| Metrics | 7 instructional scores, 1–10 |
| Missing values | 0 |
| Duplicate rows | 0 |

See [`docs/data_dictionary.md`](docs/data_dictionary.md) for every column.

## Running the preprocessing

```bash
pip install pandas numpy scikit-learn
cd notebooks
jupyter nbconvert --to notebook --execute 01_preprocessing.ipynb --inplace
```

Outputs `data/processed/data_clean.csv` (1,000 × 26) and `data/processed/preprocessing_summary.json`.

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
