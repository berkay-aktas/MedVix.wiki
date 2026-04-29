# Sprint 5 — Full Domain Coverage Test

End-to-end automated regression test covering all 20 clinical domains running Steps 1–7 of the MedVix pipeline.

## Test Methodology

- **Test runner:** Custom Python script (`test_all_domains.py`) using `requests` against the local FastAPI backend
- **Pipeline steps tested:** Load builtin dataset → Column mapping → Data preparation → Train (Random Forest) → SHAP feature importance → Bias analysis
- **Test environment:** Production-equivalent build, fresh in-memory session per domain
- **Date:** 28 April 2026

## Results

| # | Domain | Result | Time |
|---|--------|--------|------|
| 1 | cardiology | ✓ PASS | 0.7 s |
| 2 | radiology | ✓ PASS | 0.5 s |
| 3 | nephrology | ✓ PASS | 0.5 s |
| 4 | oncology-breast | ✓ PASS | 0.6 s |
| 5 | neurology | ✓ PASS | 0.4 s |
| 6 | endocrinology | ✓ PASS | 0.6 s |
| 7 | hepatology | ✓ PASS | 0.5 s |
| 8 | cardiology-stroke | ✓ PASS | 0.4 s |
| 9 | mental-health | ✓ PASS | 0.5 s |
| 10 | pulmonology | ✓ PASS | 0.5 s |
| 11 | haematology | ✓ PASS | 0.4 s |
| 12 | dermatology | ✓ PASS | 0.5 s |
| 13 | ophthalmology | ✓ PASS | 0.5 s |
| 14 | orthopaedics | ✓ PASS | 0.4 s |
| 15 | icu-sepsis | ✓ PASS | 0.5 s |
| 16 | obstetrics | ✓ PASS | 0.5 s |
| 17 | cardiology-arrhythmia | ✓ PASS | 0.5 s |
| 18 | oncology-cervical | ✓ PASS | 0.4 s |
| 19 | thyroid | ✓ PASS | 0.4 s |
| 20 | pharmacy | ✓ PASS | 0.4 s |

## Summary

- **Domains tested:** 20 / 20
- **Passed:** 20 / 20 (100%)
- **Failed:** 0
- **Total runtime:** 9.5 seconds
- **Average per domain:** ~0.5 s

## Sprint 5 Metric Achievement

| Metric | Target | Result |
|--------|--------|--------|
| Full Domain Coverage (Steps 1–7) | All 20 domains complete without errors | **PASS** — 20/20 |
| End-to-End Regression | Zero crashes across runs | **PASS** — 0 crashes |

## Conclusion

The MedVix pipeline is verified to operate correctly across all 20 clinical domains specified in the project requirements. The end-to-end test confirms that:

1. All 20 built-in datasets load successfully
2. Column mapping works for each domain's schema
3. Data preparation (train/test split, normalisation) succeeds
4. Model training (Random Forest) converges
5. SHAP feature importance computes successfully (with KernelExplainer fallback for incompatible models)
6. Bias analysis produces valid subgroup metrics

No regressions were detected from Sprint 4 acceptance criteria.
