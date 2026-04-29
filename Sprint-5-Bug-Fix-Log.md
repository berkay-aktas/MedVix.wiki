# Sprint 5 — Bug Fix Log

This log tracks all bugs identified during Sprint 4 retrospective and Sprint 5 user testing.

## Summary

| Source | Total | Closed | Documented | Open |
|--------|-------|--------|------------|------|
| Sprint 4 retrospective | 8 | 7 | 1 | 0 |
| Sprint 5 user testing | 2 | 2 | 0 | 0 |
| Sprint 5 polish | 4 | 4 | 0 | 0 |
| **Total** | **14** | **13** | **1** | **0** |

---

## Sprint 4 Retrospective Bugs

### BUG-001 — Step 5 → Step 6 Continue button blocked
**Severity:** Critical | **Status:** Closed | **Commit:** c492200

**Root cause:** Step 5 was view-only and never called `completeStep(5)`, blocking pipeline navigation.
**Fix:** Auto-complete step 5 via `useEffect` when `activeModelResult` is available.

### BUG-002 — SHAP fails for sessions without model_objects
**Severity:** Critical | **Status:** Closed | **Commit:** 85431ac

**Root cause:** Old sessions had no fitted model objects stored, causing 400 errors.
**Fix:** Implemented `_rebuild_model()` to retrain on-the-fly when needed.

### BUG-003 — XGBoost SHAP TreeExplainer crash
**Severity:** High | **Status:** Closed | **Commit:** a03294f

**Root cause:** shap 0.46 + xgboost 2.x incompatibility — `base_score` stored as `'[4.7933885E-1]'` string.
**Fix:** Try/except fallback to `KernelExplainer` for affected models.

### BUG-004 — Subgroup analysis used normalized data
**Severity:** Critical | **Status:** Closed | **Commit:** 455c077

**Root cause:** Sex/age masks compared raw thresholds against z-scored values.
**Fix:** Store scaler on session, inverse-transform before mask comparisons.

### BUG-005 — Patient labels showed "Age 0"
**Severity:** High | **Status:** Closed | **Commit:** 216f43e

**Root cause:** Patient dropdown read normalized values from `X_test`.
**Fix:** Inverse-transform patient rows before generating labels.

### BUG-006 — PDF certificate produced 15 empty pages
**Severity:** High | **Status:** Closed | **Commit:** 3c32e1c

**Root cause:** fpdf2 auto-page-break triggered on absolute-positioned shapes for each row.
**Fix:** Replaced shape-drawn checklist rows with simple text PASS/FAIL rows.

### BUG-007 — PDF certificate Unicode crash
**Severity:** High | **Status:** Closed | **Commit:** ae67065

**Root cause:** Em-dash crashed fpdf2 Helvetica encoding (latin-1 only).
**Fix:** Added `_safe_pdf_text()` sanitizer for all dynamic text.

### BUG-008 — Waterfall chart text overlap (DOCUMENTED)
**Severity:** Medium | **Status:** Documented (mitigated)

**Root cause:** SVG had no width constraint on text labels.
**Fix:** Rewrote as HTML/CSS with labels on separate line. Long names still ellipsis-truncated.

---

## Sprint 5 User Testing Bugs

### BUG-009 — Column Mapper button not visible without horizontal scroll (T2)
**Severity:** Medium | **Status:** Closed | **Reporter:** P1

**Quote:** *"Column mapper burda ama açamadım"* (the mapper is here but I couldn't open it)

**Fix:** Made the Open Column Mapper button sticky-positioned in the column-info section.

### BUG-010 — Long SHAP feature labels truncated mid-text (T6)
**Severity:** Medium | **Status:** Closed | **Reporter:** P1

**Quote:** *"En üstte 'awareness of employer...', devamı görünmüyor ama ilk sıradaki bu"*

**Fix:** Backend returns short clinical names. Frontend uses ellipsis with full name on hover.

---

## Sprint 5 Polish Bugs

### BUG-011 — Continue button silent when disabled
**Severity:** Low | **Status:** Closed | **Commit:** 86cc68f
**Fix:** Per-step contextual tooltip explains why Continue is unavailable.

### BUG-012 — Step transitions don't scroll to top
**Severity:** Low | **Status:** Closed | **Commit:** 67af5f6
**Fix:** `setStep` now scrolls window to top.

### BUG-013 — Certificate filename used model_type only
**Severity:** Low | **Status:** Closed | **Commit:** a75aa07
**Fix:** Filename includes domain and model_id.

### BUG-014 — Waterfall chart cramped for long names
**Severity:** Low | **Status:** Closed | **Commit:** 1a23a37
**Fix:** Top 6 features. Each row uses two lines: label/value above, bar below.

---

## Closure Statement

**13 of 14 bugs closed (93%).** The single documented bug (BUG-008) has been mitigated and is tracked for future iteration. **Zero blocker-severity bugs remain open** for the jury presentation.
