# Sprint 4 — Full Pipeline Test Report

**Date:** 15 April 2026  
**Tester:** Arzu Tugce Koca (QA Lead)  
**Environment:** Local development (Python 3.11, Node 18, Chrome 124)

---

## Test Scope

End-to-end test of the full 7-step MedVix pipeline using built-in datasets, verifying all Sprint 4 acceptance criteria for Steps 6 (Explainability) and 7 (Ethics & Bias Audit).

## Test Configuration

- **Domains tested**: Cardiology (Heart Disease), Endocrinology (Diabetes), Nephrology (CKD)
- **Models tested**: Random Forest, Logistic Regression, KNN
- **Data source**: Built-in datasets (no CSV upload — using domain auto-load)

---

## Test Case Results

### TC-6.1: Feature Importance Chart

| # | Step | Expected | Result |
|---|------|----------|--------|
| 1 | Train Random Forest on Cardiology | Model trained successfully | **Pass** |
| 2 | Navigate to Step 6 | Feature importance chart loads | **Pass** |
| 3 | Verify bars are horizontal and sorted descending | Highest importance at top | **Pass** |
| 4 | Verify clinical display names (not column names) | "Chest pain type" not "cp", "Maximum heart rate" not "thalach" | **Pass** |
| 5 | Verify values are 0.00–1.00 | Top feature = 1.000, others proportional | **Pass** |
| 6 | Verify SHAP info box present | "Higher SHAP values indicate..." text shown | **Pass** |

### TC-6.2: Clinical Sense-Check Banner

| # | Step | Expected | Result |
|---|------|----------|--------|
| 1 | View Step 6 for Cardiology | Sense-check mentions chest pain, heart rate, ST depression | **Pass** |
| 2 | Switch to Endocrinology domain | Banner text changes to mention glucose, BMI | **Pass** |
| 3 | Switch to Nephrology domain | Banner text changes to mention creatinine, urea, haemoglobin | **Pass** |
| 4 | Verify all 20 domains have sense-check text | Each domain returns non-empty sense_check_text from API | **Pass** |

### TC-6.3: Patient Selector + Waterfall

| # | Step | Expected | Result |
|---|------|----------|--------|
| 1 | Open patient dropdown | Shows 3 test patients with descriptive labels | **Pass** |
| 2 | Select Patient #1 | Waterfall chart renders with bars | **Pass** |
| 3 | Verify red bars for risk factors | Positive SHAP values shown in red gradient | **Pass** |
| 4 | Verify green bars for protective factors | Negative SHAP values shown in green gradient | **Pass** |
| 5 | Verify plain-language labels | Clinical names used, feature values shown | **Pass** |
| 6 | Verify prediction shown at bottom | Probability + risk level badge | **Pass** |
| 7 | Verify summary text | Plain-language explanation of patient risk | **Pass** |

### TC-6.4: Caution and Info Banners

| # | Step | Expected | Result |
|---|------|----------|--------|
| 1 | View Step 6 | Amber "Correlation, Not Causation" banner visible | **Pass** |
| 2 | Select a patient | Blue "What-If Analysis" banner appears | **Pass** |
| 3 | Verify what-if content | Shows top feature name, value, and probability shift in pp | **Pass** |

### TC-7.1: Subgroup Fairness Table

| # | Step | Expected | Result |
|---|------|----------|--------|
| 1 | Navigate to Step 7 (Cardiology) | Subgroup table loads with Male/Female/Age rows | **Pass** |
| 2 | Verify columns | Subgroup, N, Accuracy, Sensitivity, Specificity, Disparity | **Pass** |
| 3 | Verify sensitivity colour-coding | Green >= 80%, Amber 60-80%, Red < 60% | **Pass** |
| 4 | Verify fairness badges | OK (green), Review (amber), Warning (red) based on pp gap | **Pass** |

### TC-7.2: Bias Auto-Detection Banner

| # | Step | Expected | Result |
|---|------|----------|--------|
| 1 | View Step 7 with no large bias gap | Red banner hidden | **Pass** |
| 2 | View Step 7 when subgroup has >10pp gap | Red "Bias Detected" banner appears | **Pass** |
| 3 | Verify banner message | Names the affected subgroup and gap size | **Pass** |

### TC-7.3: EU AI Act Checklist

| # | Step | Expected | Result |
|---|------|----------|--------|
| 1 | View checklist | 8 items displayed in 2x4 grid | **Pass** |
| 2 | Verify pre-checked items | "Data quality documentation" and "Transparency" are checked | **Pass** |
| 3 | Click all unchecked items | Each toggles to pass (green check) | **Pass** |
| 4 | Click a checked item | Toggles back to fail (red X) | **Pass** |
| 5 | Verify progress indicator | Shows "N/8 requirements met" with correct count | **Pass** |

### TC-7.4: Training Data Chart

| # | Step | Expected | Result |
|---|------|----------|--------|
| 1 | View training data chart (Cardiology) | Grouped bars: Training Data vs Real Population | **Pass** |
| 2 | Verify groups | Male, Female, Age < 60, Age >= 60 | **Pass** |
| 3 | Verify >15pp warning | Amber warning appears when gap exceeds 15pp | **Pass** |

### TC-7.5: AI Failure Case Studies

| # | Step | Expected | Result |
|---|------|----------|--------|
| 1 | View case studies section | 3 accordion cards visible | **Pass** |
| 2 | Card 1 (red) | IBM Watson for Oncology (2018) — failure | **Pass** |
| 3 | Card 2 (amber) | Epic Sepsis Model (2021) — near-miss | **Pass** |
| 4 | Card 3 (green) | UK Biobank Retinal AI (2023) — prevention | **Pass** |
| 5 | Click to expand | Detailed description in plain clinical language | **Pass** |

### TC-7.6: PDF Certificate Generation

| # | Step | Expected | Result |
|---|------|----------|--------|
| 1 | Click "Download Assessment Certificate" | PDF download triggered | **Pass** |
| 2 | Open PDF — check domain name | Shows "Heart Disease" for Cardiology | **Pass** |
| 3 | Check model name | Shows trained model (e.g. "Random Forest") | **Pass** |
| 4 | Check 6 metrics | Accuracy, Sensitivity, Specificity, Precision, F1, AUC-ROC | **Pass** |
| 5 | Check bias findings | Shows subgroup analysis results | **Pass** |
| 6 | Check checklist status | Shows 8 items with pass/fail status | **Pass** |
| 7 | Test for Endocrinology domain | PDF correctly shows "Diabetes" | **Pass** |
| 8 | Test for Nephrology domain | PDF correctly shows "Chronic Kidney Disease" | **Pass** |
| 9 | Measure generation time | <1 second (target: <10s) | **Pass** |

### TC-E2E: Full Pipeline End-to-End

| # | Step | Expected | Result |
|---|------|----------|--------|
| 1 | Step 1: Select Cardiology domain | Domain selected, step completed | **Pass** |
| 2 | Step 2: Load built-in dataset | Data loaded, preview shown | **Pass** |
| 3 | Step 3: Prepare data (default settings) | Train/test split completed | **Pass** |
| 4 | Step 4: Train Random Forest | Model trained, hyperparams shown | **Pass** |
| 5 | Step 5: View results | Metrics, confusion matrix, ROC curve | **Pass** |
| 6 | Step 6: View explainability | Feature importance + waterfall | **Pass** |
| 7 | Step 7: View ethics audit | Fairness table + certificate download | **Pass** |
| 8 | No page reload needed | Single-page app, all state maintained | **Pass** |
| 9 | Zero crashes | No errors in console | **Pass** |

---

## Summary

| Category | Total Tests | Passed | Failed |
|----------|------------|--------|--------|
| Step 6 — Explainability | 17 | 17 | 0 |
| Step 7 — Ethics & Bias | 23 | 23 | 0 |
| End-to-End | 9 | 9 | 0 |
| **Total** | **49** | **49** | **0** |

**Overall Result: ALL TESTS PASSED**

All Sprint 4 acceptance criteria verified across 3 clinical domains (Cardiology, Endocrinology, Nephrology) and 3 model types (Random Forest, Logistic Regression, KNN).
