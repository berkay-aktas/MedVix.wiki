# Sprint 4 — Weekly Progress Report

**Sprint:** 4 (Steps 6 & 7 — Explainability & Ethics)  
**Period:** Weeks 7-8 (1 Apr – 15 Apr 2026)  
**Team:** Berkay Aktas, Arzu Tugce Koca, Nisanur Konur, Ozge Altinok

---

## Sprint Goal

Implement the full explainability pipeline (Step 6) with SHAP-based feature importance and single-patient waterfall explanations, plus the ethics and bias audit (Step 7) with subgroup fairness analysis, EU AI Act compliance checklist, AI failure case studies, and PDF certificate generation.

## Velocity

| Metric | Value |
|--------|-------|
| Stories committed | 5 (MV-US-020 to MV-US-024) |
| Story points committed | 23 |
| Story points completed | 23 |
| Velocity | 23 pts/sprint |
| Stories carried to Sprint 5 | 0 |

## Completed User Stories

| ID | Title | Points | Assignee | Status |
|----|-------|--------|----------|--------|
| MV-US-020 | View global SHAP feature importance | 5 | Berkay, Ozge | Done |
| MV-US-021 | View single-patient SHAP waterfall | 5 | Berkay, Ozge | Done |
| MV-US-022 | View subgroup fairness table | 5 | Berkay, Ozge | Done |
| MV-US-023 | Complete EU AI Act compliance checklist | 3 | Ozge | Done |
| MV-US-024 | Download PDF summary certificate | 5 | Berkay | Done |

## Key Deliverables

### Step 6 — Explainability
- **Feature importance chart**: Horizontal SHAP bars with clinical display names, sorted descending, normalised 0.00–1.00
- **Clinical sense-check banner**: Domain-specific text for all 20 clinical domains, updates on domain switch
- **Patient selector + waterfall**: 3 test patients in dropdown, SVG waterfall with red (risk) / green (protective) bars
- **Caution banner**: Amber "associations not causes" warning
- **What-if banner**: Blue info banner showing top feature probability shift

### Step 7 — Ethics & Bias Audit
- **Subgroup fairness table**: Male/Female/Age splits with colour-coded sensitivity and OK/Review/Warning tags
- **Bias auto-detection banner**: Red banner auto-appears when any subgroup sensitivity >10pp below overall
- **EU AI Act checklist**: 8 toggleable items, 2 pre-checked, with compliance progress indicator
- **Training data chart**: Training vs. real population comparison bars with >15pp gap warning
- **AI failure case studies**: 3 accordion cards (IBM Watson failure, Epic Sepsis near-miss, UK Biobank prevention)
- **PDF certificate**: POST /api/generate-certificate endpoint producing PDF with domain, model, 6 metrics, bias findings, checklist status

### Backend Architecture
- SHAP computation uses model-appropriate explainers: TreeExplainer (RF, DT, XGBoost, LightGBM), LinearExplainer (Logistic Regression), KernelExplainer (KNN, SVM, NB)
- Fitted model objects stored on session for SHAP access
- fpdf2 for lightweight PDF certificate generation (<10s)
- All 20 domains configured with sense_check_text, subgroup_columns, population_stats

## Sprint 4 Metrics

| Metric | Target | Result |
|--------|--------|--------|
| Bias detection accuracy | Hidden <=10pp, visible >10pp | Pass |
| Checklist toggle | All 8 toggle, 2 pre-checked | Pass |
| Certificate content | Domain, model, 6 metrics, bias, checklist | Pass |
| Certificate generation time | <10 seconds | Pass (<1s) |
| End-to-end flow | Steps 1-7, zero crashes | Pass |
| Clinical language audit | 0 raw column names | Pass |
| Domain count (Steps 6-7) | All 20 domains | Pass |

## Burndown

Sprint 4 was completed on schedule. All 23 story points delivered by the April 15 deadline with no carryover to Sprint 5.

## Risks & Issues

- **KernelExplainer performance**: For KNN/SVM/NB models, SHAP computation can be slower (~5-10s). Mitigated by sampling background data to 50 rows.
- **Multiclass domains**: Dermatology, Cervical Cancer, and Thyroid are multiclass. SHAP values averaged across classes for global importance.

## Next Sprint (Sprint 5)

Sprint 5 focuses on polish, accessibility, and final testing before the jury presentation on May 6.
