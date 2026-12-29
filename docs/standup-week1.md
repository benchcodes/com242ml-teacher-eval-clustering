# Week 1 stand-up — kickoff

> **Update (Dec 29, 2026):** All open tasks now start **Tuesday, January 5, 2027** on ClickUp. The literature review is due **Jan 11**, and a teacher roster + privacy-decision task (Jhon Roy, due **Jan 15**) was added so the dashboard can look up a teacher by name and show a Teaching Profile Report (anonymous labels unless privacy is approved). Bench is assigned only to final checking (submission checklist + final review & submission) and oversees all tasks.

**Date:** Thursday, December 3, 2026 · 30 minutes
**Attendees:** Bench Culubong, John Senita, Jonald Rodulfo, Leona Charlize De Chavez, Jhon Roy Gamboa
**Next stand-up:** Friday, December 11, 2026

## Status

| Owner | Item | Status |
|---|---|---|
| Bench | GitHub repo, folder structure, board check, weekly stand-up | Done — repo live, `/data /notebooks /dashboard /reports /docs` created, all 11 ClickUp tasks have an owner and a due date |
| Bench | Data cleaning: row-center 7 metrics, z-score, data dictionary | In progress — `01_preprocessing.ipynb` and `data_clean.csv` (1,000 × 26) ready for review |
| Leona | Literature review (Mabena et al., 2021) + limitations | Not started — due Jan 11 |
| Jhon Roy | Teacher roster + privacy decision (`teacher_roster.csv`) | Scheduled — start Jan 5, due Jan 15 |
| John | EDA + PCA | Scheduled — start Jan 5, due Jan 8 |
| Jonald | Clustering (K-Means, HDBSCAN) | Scheduled — start Jan 5, due Jan 15 |
| Jhon Roy | Streamlit dashboard (incl. Teacher Report tab), slides | Scheduled — start Jan 5, due Jan 28 / Jan 29 |

## Decisions

1. **Seven instructional metrics only.** `Overall_Student_Feedback` is excluded from all model inputs and used only to describe clusters after the fact.
2. **Row-center, then z-score.** Row-centering removes each session's overall leniency so clusters describe the *shape* of teaching; z-scoring puts all seven metrics on the same scale.
3. **No leakage.** `Teaching_Quality_Score` / `Teaching_Quality_Class` never enter the model; the given Low/Medium/High label is only used to check agreement after clustering.
4. **Branching:** one branch per member (`feat/eda-pca`, `feat/clustering`, `feat/dashboard`, `docs/report`), merged into `main` by Bench.

## Blockers / risks

- **Dataset provenance is unknown.** The public Kaggle dataset does not document how the 1,000 sessions were sampled. This goes in the limitations section.
- **One subject area** (College Chinese teaching) — no cross-discipline generalisation.
- **Sessions are not teachers.** Teacher-level statements must be phrased as aggregate tendencies.

## Action items before Dec 11

- [ ] Bench: post the repo link in the ClickUp setup task.
- [ ] Bench: review `data_clean.csv` with John before EDA starts.
- [ ] Leona: draft the literature synthesis and confirm the limitations wording.
- [ ] Everyone: pull `main` and create your working branch.
