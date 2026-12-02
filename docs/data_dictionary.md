# Data dictionary — `data_clean.csv`

**Source:** `data/raw/Teaching_Evaluation_Dataset_with_Target.csv` — public *College Chinese Teaching Evaluation Dataset* (Kaggle, `ziya07`).
**Grain:** one row = one teaching evaluation session.
**Size:** 1,000 sessions × 26 columns; 50 teachers; 20 sessions per teacher; dates 2024-01-08 to 2024-05-20.
**Missing values:** 0. **Duplicate rows:** 0.

## Identifiers and metadata (not model inputs)

| Column | Type | Description |
|---|---|---|
| `Teacher_ID` | int | Teacher identifier (50 teachers). Kept for joins and teacher-level summaries only. |
| `Session_Date` | date | Date the session was evaluated. |
| `Temporal_Session_Index` | int | Session number within the teacher's sequence (1–20). |

## Instructional metrics — raw scores (1–10 scale)

| Column | Min | Max | Mean | SD |
|---|---|---|---|---|
| `Delivery_Effectiveness` | 5 | 10 | 7.56 | 1.70 |
| `Linguistic_Clarity` | 4 | 10 | 6.99 | 1.96 |
| `Student_Interaction` | 3 | 10 | 6.50 | 2.33 |
| `Student_Engagement` | 4 | 10 | 6.95 | 2.02 |
| `Classroom_Management` | 5 | 10 | 7.44 | 1.68 |
| `Teaching_Material_Quality` | 4 | 10 | 7.06 | 1.95 |
| `Innovation_in_Teaching` | 3 | 10 | 6.52 | 2.25 |

These seven are the **only** variables the models are allowed to see.

## Row-centered metrics (`*_centered`)

Each value is the raw metric minus that session's mean across the seven metrics. Row sums are zero, so the values describe the *shape* of a session (relative strengths and gaps), not its overall level.

| Column | Description |
|---|---|
| `Delivery_Effectiveness_centered` | Raw score minus the session's 7-metric mean. |
| `Linguistic_Clarity_centered` | Same transformation. |
| `Student_Interaction_centered` | Same transformation. |
| `Student_Engagement_centered` | Same transformation. |
| `Classroom_Management_centered` | Same transformation. |
| `Teaching_Material_Quality_centered` | Same transformation. |
| `Innovation_in_Teaching_centered` | Same transformation. |

## Model inputs (`z_*`)

Standardised row-centered metrics (mean 0, standard deviation 1 across the 1,000 sessions, population SD as in scikit-learn's `StandardScaler`). These seven columns are what PCA, K-Means and HDBSCAN consume.

| Column |
|---|
| `z_Delivery_Effectiveness` |
| `z_Linguistic_Clarity` |
| `z_Student_Interaction` |
| `z_Student_Engagement` |
| `z_Classroom_Management` |
| `z_Teaching_Material_Quality` |
| `z_Innovation_in_Teaching` |

## Descriptive / evaluation columns (never model inputs)

| Column | Type | Description |
|---|---|---|
| `Overall_Student_Feedback` | float | Overall feedback score (4.02–9.32; mean 7.00, SD 0.82). **Excluded from all model inputs**; used only to describe clusters after the fact. |
| `Teaching_Quality_Class` | category | Given label: Low 363, Medium 632, High 5. Used only to check whether clusters reproduce the given quality bands (ARI), never as a feature. |

## Columns dropped from the raw file

| Column | Reason |
|---|---|
| `Teaching_Quality_Score` | Target variable computed from the metrics — leakage. |
| `Session_Duration_Minutes` | 40–120 minutes; a longer class is not a better class. |

## Limitations

- Provenance of the dataset is undocumented; sampling method is unknown.
- One subject area only (College Chinese teaching), so findings do not generalise to other disciplines.
- Sessions are not teachers: clusters describe evaluation sessions, and any teacher-level statement is an aggregate tendency.
