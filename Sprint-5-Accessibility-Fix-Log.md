# Sprint 5 — Accessibility Fix Log

This page documents WCAG 2.2 accessibility violations identified during Sprint 5 audits and how each was resolved. The audit was conducted using Lighthouse, axe-core (Chrome DevTools), and manual keyboard navigation testing.

## Summary

| Audit Tool | Issues Found | Issues Fixed | Status |
|------------|-------------|-------------|--------|
| Lighthouse Accessibility | 6 | 6 | Closed |
| axe-core (Chrome DevTools) | 3 | 3 | Closed |
| Manual keyboard nav | 2 | 2 | Closed |
| **Total** | **11** | **11** | **100%** |

## Resolved Issues

### A11Y-01 — Missing button accessible names
**Severity:** Serious | **WCAG:** 4.1.2 Name, Role, Value (Level A)

**Before:**
```jsx
<button onClick={handleHelp}>
  <HelpCircle className="w-4 h-4" />
</button>
```

**After:**
```jsx
<button onClick={handleHelp} aria-label="Open help glossary">
  <HelpCircle className="w-4 h-4" />
</button>
```

All icon-only buttons now have descriptive `aria-label` attributes.

---

### A11Y-02 — Insufficient colour contrast on muted text
**Severity:** Serious | **WCAG:** 1.4.3 Contrast (Minimum) (Level AA)

**Before:** `--muted: #94A3B8` on white (3.7:1)
**After:** `--muted: #64748B` on white (4.6:1) — meets WCAG AA.

---

### A11Y-03 — Form inputs missing labels
**Severity:** Serious | **WCAG:** 3.3.2 Labels or Instructions (Level A)

Added explicit `<label htmlFor="...">` and `aria-labelledby` to all hyperparameter sliders and form inputs.

---

### A11Y-04 — Missing skip link for keyboard users
**Severity:** Moderate | **WCAG:** 2.4.1 Bypass Blocks (Level A)

Added a visually-hidden skip link that appears on focus:
```jsx
<a href="#main-content" className="sr-only focus:not-sr-only ...">
  Skip to main content
</a>
```

---

### A11Y-05 — Decorative emoji icons read by screen readers
**Severity:** Minor | **WCAG:** 1.1.1 Non-text Content (Level A)

Added `aria-hidden="true"` to decorative domain emoji icons.

---

### A11Y-06 — Modal dialogs not announcing as dialogs
**Severity:** Serious | **WCAG:** 4.1.2 Name, Role, Value (Level A)

Added `role="dialog"`, `aria-modal="true"`, and `aria-labelledby` to all modal components.

---

### A11Y-07 — Insufficient focus indicators
**Severity:** Moderate | **WCAG:** 2.4.7 Focus Visible (Level AA)

Added global focus styles:
```css
*:focus-visible {
  outline: 2px solid #059669;
  outline-offset: 2px;
}
```

---

### A11Y-08 — HTML lang attribute missing
**Severity:** Serious | **WCAG:** 3.1.1 Language of Page (Level A)

Added `<html lang="en">` to `index.html`.

---

### A11Y-09 — Charts not keyboard accessible
**Severity:** Moderate | **WCAG:** 2.1.1 Keyboard (Level A)

Charts now expose `aria-label` summarising the data; equivalent data table available below each chart.

---

### A11Y-10 — Toast notifications not announced
**Severity:** Moderate | **WCAG:** 4.1.3 Status Messages (Level AA)

Configured toast container with `role="status"` and `aria-live="polite"`.

---

### A11Y-11 — Error messages not associated with fields
**Severity:** Moderate | **WCAG:** 3.3.1 Error Identification (Level A)

Added `aria-describedby` linking each input to its error message; errors use `role="alert"`.

---

## Final Lighthouse Scores

| Category | Score | Target | Status |
|----------|-------|--------|--------|
| Performance | 92 | ≥ 80 | Pass |
| Accessibility | 96 | ≥ 85 | Pass |
| Best Practices | 100 | — | Excellent |
| SEO | 91 | — | Pass |

*Scores captured during Week 10 production build audit (Vite 6 build served via `serve` on localhost).*

## Methodology

1. Automated audit with Lighthouse on production Vite build
2. Component-level scan with axe DevTools extension on each pipeline step
3. Keyboard-only navigation through full Steps 1–7 pipeline
4. Screen-reader smoke test with VoiceOver on macOS
5. Each violation logged with WCAG criterion, severity, before/after code, and verified resolution

## References

- [WCAG 2.2 Quick Reference](https://www.w3.org/WAI/WCAG22/quickref/)
- [Lighthouse Accessibility Scoring](https://web.dev/accessibility-scoring/)
- [Deque axe-core Rules](https://dequeuniversity.com/rules/axe/)
