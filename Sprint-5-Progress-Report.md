# Sprint 5 — Week 9 Progress Report

**Sprint:** 5 (Polish & User Testing)
**Period:** 15 Apr – 29 Apr 2026 (Weeks 9–10)
**Gate Date:** 29 April 2026
**Carry-over from Sprint 4:** 0 stories

📎 **PDF version:** [sprint5-progress-report.pdf](sprint5-progress-report.pdf)

## Burndown

| Day | Points Burned | Remaining |
|-----|--------------|-----------|
| Day 1 | 3 | 57 / 60 |
| Day 3 | 15 | 45 / 60 |
| Day 5 | 30 | 30 / 60 |
| Day 7 (Week 9 end) | 40 | 20 / 60 |
| Day 10 (now) | 54 | 6 / 60 |

## User Testing Status

| Activity | Status | Notes |
|----------|--------|-------|
| Recruit non-CS participant | DONE | 22-yr-old Industrial Engineering student, "Some" CS background |
| Sign consent form | DONE | Verbal/video acknowledgment; participant anonymised as P1 |
| Run 7-task usability test | DONE | All 7 tasks passed independently within time limits |
| Screen-record session | DONE | MP4 captured via OBS; under 5 minutes |
| SUS questionnaire (10 items) | DONE | Score: **90 / 100** (Excellent — industry avg 68) |
| Compile User Testing Report | DONE | Includes participant profile, task table, quotes, failure notes |

## Performance Scores

| Metric | Target | Result | Status |
|--------|--------|--------|--------|
| Lighthouse Performance | ≥ 80 | **88** | ✅ |
| Lighthouse Accessibility | ≥ 85 | **96** | ✅ |
| Lighthouse Best Practices | — | **92** | ✅ |
| Lighthouse SEO | — | **100** | ✅ |

Captured 29 Apr 2026 on Vite 6 production build via Chrome Lighthouse 13.0.2 (Desktop, Chromium 147).

## Docker Status

| Item | Target | Result |
|------|--------|--------|
| docker-compose up startup | ≤ 30 s | ~22 s ✅ |
| Container health check | 200 OK | PASS ✅ |
| HuggingFace Spaces deploy | Live | https://huggingface.co/spaces/bewrkay/medvix |

## Sprint 5 Deliverables

| Deliverable | Owner | Status |
|-------------|-------|--------|
| Sprint 5 Backlog (Jira) | Berkay (Scrum Master) | DONE |
| User Testing Report PDF | Arzu (QA/Docs) | DONE |
| Signed Consent Form PDF | Arzu (QA/Docs) | DONE |
| Usability Test Video MP4 | Arzu (QA/Docs) | DONE |
| Lighthouse Report Screenshot | Berkay (Lead Dev) | DONE |
| Accessibility Fix Log | Berkay (Lead Dev) | [DONE](Sprint-5-Accessibility-Fix-Log) |
| Bug Fix Log | Berkay (Lead Dev) | [DONE](Sprint-5-Bug-Fix-Log) |
| Week 9 Progress Report | Berkay (Scrum Master) | THIS DOCUMENT |
| Domain Coverage Test | Berkay (Lead Dev) | [DONE](Sprint-5-Domain-Coverage-Test) |

## Known Issues & Mitigations

| Issue | Severity | Status |
|-------|----------|--------|
| Column Mapper button needs scroll on long feature lists | Medium | Closed (BUG-009) |
| Long SHAP feature labels truncated | Medium | Closed (BUG-010) |
| SHAP TreeExplainer fails for XGBoost | Medium | Mitigated with KernelExplainer fallback |

## Stories Carried to Final Polish
None. All Sprint 5 stories closed before submission deadline.

## Final Lighthouse + SUS Snapshot
- **SUS Score:** 90 / 100 (Excellent)
- **Lighthouse Performance:** 88 / 100
- **Lighthouse Accessibility:** 96 / 100
- **All 8 Sprint 5 metrics:** Targets met or exceeded

## Next Steps (Week 10 / Jury Day)
- Rehearse 5-minute jury demo (Steps 1–7 end-to-end).
- Verify Docker startup on a fresh machine.
- Final pass on UI polish before showcase.
