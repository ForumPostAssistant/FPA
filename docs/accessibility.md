# Accessibility (WCAG 2.1 Level AA)

Forum Post Assistant (FPA) targets **[WCAG 2.1 Level AA](https://www.w3.org/TR/WCAG21/)** for all user-facing HTML/CSS/JS. This is a project requirement alongside PSR-12, HTML5, and PHP 7.4+.

**Version:** 2.0.0-alpha.1  
**Reference:** [How to Meet WCAG 2.1 (Quick Reference)](https://www.w3.org/WAI/WCAG21/quickref/?versions=2.1&levels=aa)

---

## 1. Policy

| Item | Standard |
|------|----------|
| **Target** | WCAG 2.1 **Level AA** |
| **Scope** | Locale shells (`fpa-*.php`), future Joomla views, and diagnostic output UI |
| **Not in scope (today)** | Third-party Joomla templates outside FPA markup |
| **Regression** | New UI must not reduce accessibility; fix AA failures before release |

Level AAA is not required unless explicitly requested for specific features.

---

## 2. WCAG principles (summary for FPA)

### 2.1 Perceivable

| Guideline | AA expectation | FPA practice |
|-----------|----------------|--------------|
| **1.1 Text alternatives** | Non-text content has text alternatives | Decorative icons: `aria-hidden="true"`; functional icons need visible text or `aria-label` |
| **1.3 Adaptable** | Semantic structure | Use `header`, `nav`, `main`, `footer`; logical heading order (`h1` → `h2` …) |
| **1.4 Distinguishable** | Contrast, resize, no loss of content | Normal text **4.5:1**; large text **3:1**; UI components/graphics **3:1**; support **200% zoom**; don’t rely on color alone |

### 2.2 Operable

| Guideline | AA expectation | FPA practice |
|-----------|----------------|--------------|
| **2.1 Keyboard** | All functionality via keyboard | Bootstrap components; test toggler, links, skip link |
| **2.4 Navigable** | Skip link, page title, focus order, link purpose | Skip to `#main`; descriptive `<title>`; `tabindex="-1"` on main for skip target; meaningful `href` or disabled controls |
| **2.4.7 Focus Visible** | Keyboard focus visible | `:focus-visible` outline in shell CSS; don’t remove outlines without replacement |
| **2.5 Input modalities** | Pointer targets (2.5.5 AAA optional) | Aim for **44×44 CSS px** minimum touch targets on primary controls |

### 2.3 Understandable

| Guideline | AA expectation | FPA practice |
|-----------|----------------|--------------|
| **3.1 Readable** | Page language | `<html lang="en">` (or locale code per file) |
| **3.2 Predictable** | Consistent navigation | Shared navbar/footer across locale shells |
| **3.3 Input assistance** | Labels, errors (when forms exist) | Associate `<label>` with inputs; describe errors in text |

### 2.4 Robust

| Guideline | AA expectation | FPA practice |
|-----------|----------------|--------------|
| **4.1 Compatible** | Valid markup, name/role/value | Prefer native elements; correct ARIA on custom widgets; test with assistive tech |

---

## 3. Implementation patterns (locale shells)

These patterns are implemented in `fpa-en.php` and required in new `fpa-*.php` files.

### 3.1 Document

```html
<html lang="en">
<head>
  <title>Descriptive page title — Forum Post Assistant</title>
  <meta name="description" content="…">
</head>
```

### 3.2 Landmarks

```html
<a class="visually-hidden-focusable …" href="#main">Skip to content</a>
<header>
  <nav aria-label="Primary">…</nav>
</header>
<main id="main" tabindex="-1">…</main>
<footer>…</footer>
```

- **`tabindex="-1"`** on `main` lets the skip link move focus into primary content (focus not lost to inert container).

### 3.3 Navigation

- One **`aria-label`** on primary `nav` (e.g. `Primary`).
- **Current page:** `aria-current="page"` on the active link.
- **Unavailable items:** use `<span class="nav-link disabled" aria-disabled="true">` — not `href="#"` placeholders.
- **Brand:** link to the locale home URL with clear text (not icon-only).

### 3.4 Icons (Font Awesome)

- Decorative: `aria-hidden="true"` when visible text is beside the icon.
- Icon-only control: `aria-label` on the control (e.g. toggler `aria-label="Toggle navigation"`).

### 3.5 Focus and motion (shell CSS)

```css
:focus-visible {
  outline: 3px solid #0a58ca;
  outline-offset: 2px;
}
@media (prefers-reduced-motion: reduce) {
  /* limit animation/transition/scroll-behavior */
}
```

### 3.6 Diagnostic content (future)

- Use `<table>` with `<caption>` and `<th scope="col|row">` for tabular diagnostics.
- Use `<dl>` for key/value environment pairs where appropriate.
- Escape output ([Security — XSS](security.md#51-output-encoding-xss-prevention)); screen readers still read escaped text correctly.
- For status: use text + icon/color; don’t use color alone (WCAG 1.4.1).

---

## 4. Color and contrast

| Content | Minimum contrast (AA) |
|---------|------------------------|
| Normal text (&lt; 18pt / 14pt bold) | **4.5:1** against background |
| Large text (≥ 18pt / 14pt bold) | **3:1** |
| UI components & graphical objects | **3:1** |

**Bootstrap notes:**

- Avoid `text-white-50` for essential text on dark backgrounds; prefer full-contrast `text-white` or verified custom colors.
- `text-body-secondary` for long body copy: verify contrast in light and dark modes.
- Test theme changes with a contrast checker.

Tools: [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/), browser DevTools accessibility pane.

---

## 5. Testing checklist (Level AA)

Run before merging UI changes:

### Automated

- [ ] [axe DevTools](https://www.deque.com/axe/devtools/) or Lighthouse Accessibility — **0 serious issues** on target pages
- [ ] HTML validator (no critical parsing errors)

### Manual

- [ ] **Keyboard only:** Tab through all interactive elements; skip link works; focus order logical; focus visible
- [ ] **Screen reader:** NVDA, JAWS, or VoiceOver — landmarks, headings, nav labels announced correctly
- [ ] **Zoom 200%:** No horizontal scroll for main content; no clipped text
- [ ] **Reduced motion:** OS “reduce motion” on — no essential information in motion only
- [ ] **Contrast:** Sample text and controls meet ratios in §4

### Locale shells

- [ ] `lang` matches file locale
- [ ] `<title>` unique and descriptive per page
- [ ] Heading hierarchy has one `h1` per page

---

## 6. Forms and dynamic UI (future)

When adding filters, exports, or actions:

| Requirement | Technique |
|-------------|-----------|
| Labels | `<label for="id">` or `aria-labelledby` |
| Required fields | `required` + visible text; `aria-required="true"` if needed |
| Errors | Link messages to fields with `aria-describedby`; use `role="alert"` for summary |
| Live updates | `aria-live="polite"` for non-critical status; avoid excessive announcements |
| Modals | Trap focus, restore focus on close, `aria-modal="true"` (Bootstrap modal patterns) |

---

## 7. Joomla integration (planned)

- Reuse FPA partials/templates so admin diagnostics inherit the same landmarks and skip link.
- Respect Joomla admin template only where FPA does not control markup; document gaps.
- Follow Joomla accessibility guidance for core form fields when embedding in admin views.

---

## 8. Exceptions and roadmap

| Item | Status |
|------|--------|
| Placeholder About/Contact | Disabled controls until real destinations exist |
| Third-party CDN assets | Bootstrap/FA; ensure focus styles not overridden |
| Full VPAT / accessibility statement page | Optional public page when product matures |

---

## 9. Related documentation

- [Development — accessibility](development.md#accessibility-wcag-21-level-aa)
- [Architecture](architecture.md)
- [Installation — post-install checks](installation.md#post-install-checks)
- [W3C — WCAG 2.1](https://www.w3.org/TR/WCAG21/)
- [W3C — Understanding WCAG 2.1](https://www.w3.org/WAI/WCAG21/Understanding/)
