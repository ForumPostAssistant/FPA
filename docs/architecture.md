# Forum Post Assistant — Architecture (v2 rewrite)

**Scope:** This document describes the current architecture of the v2 rewrite as implemented in `fpa-en.php` at the repository root. It is based on a file-level audit performed when the codebase consisted of that single entry shell.

**Version:** 2.0.0-alpha.1 (per file PHPDoc)  
**Last updated:** 2026-05-16

---

## 1. Executive summary

`fpa-en.php` is an **English-locale, server-rendered HTML5 page shell** intended to run in a **Joomla!** environment on **PHP 7.4+**. It combines a thin PHP preamble (strict types, metadata in PHPDoc) with a **Bootstrap 5** layout and **Font Awesome 6** icons loaded from public CDNs.

There is **no application backend**, routing layer, autoloading, or data layer in the repository yet. The file is a **presentation scaffold** ready for diagnostic UI, includes, and Joomla integration.

```mermaid
flowchart TB
    subgraph client [Browser]
        HTML[Parsed HTML5 document]
        BS[Bootstrap CSS/JS]
        FA[Font Awesome CSS + webfonts]
    end

    subgraph server [PHP 7.4+ host]
        FPA[fpa-en.php]
    end

  FPA -->|text/html| HTML
  HTML --> BS
  HTML --> FA
  BS -->|collapse navbar| HTML
```

---

## 2. Repository layout (current)

| Path | Role |
|------|------|
| `README.md` | Project overview and doc index |
| `fpa-en.php` | Locale shell + inline markup (sole PHP entry today) |
| `docs/architecture.md` | This document |
| `docs/installation.md` | Requirements and deployment |
| `docs/development.md` | Standards and local workflow |
| `docs/cdn-and-assets.md` | Pinned CDN versions and SRI |
| `docs/security.md` | Threat model, deployment, secure coding |
| `docs/accessibility.md` | WCAG 2.1 Level AA policy and testing |

No `composer.json`, build pipeline, vendored assets directory, or additional locale files exist yet.

---

## 3. Runtime model

### 3.1 Request flow

1. Web server maps a URL to `fpa-en.php` (exact deployment path TBD for Joomla).
2. PHP executes the opening block: PHPDoc is ignored at runtime; `declare(strict_types=1);` applies to **calls made in this file** toward user-defined functions (none defined yet).
3. PHP closes (`?>`) and emits static HTML with one dynamic fragment: `date('Y')` in the footer.
4. Browser fetches Bootstrap and Font Awesome from CDNs; Bootstrap JS initializes the collapsible navbar.

### 3.2 Execution characteristics

| Aspect | Current behavior |
|--------|------------------|
| **State** | Stateless; no sessions, cookies, or DB |
| **Caching** | None defined in-file; CDN assets cache per browser/CDN policy |
| **I18n** | English only (`lang="en"`); filename convention `fpa-en` implies future `fpa-*.php` siblings |
| **Error handling** | None; relies on PHP/server defaults |

---

## 4. Layered view

```mermaid
flowchart TB
    subgraph L1 [Documentation layer]
        PHPDoc[File PHPDoc block]
    end

    subgraph L2 [PHP layer — minimal]
        Strict[declare strict_types=1]
        Dynamic[date Y in footer]
    end

    subgraph L3 [Markup layer]
        Head[head: meta + CDN links]
        Nav[sticky navbar]
        Main[main content region]
        Foot[footer]
    end

    subgraph L4 [Client assets — CDN]
        BSCSS[Bootstrap 5.3.8 CSS]
        BSJS[Bootstrap 5.3.8 bundle JS]
        FACSS[Font Awesome 6.5.2 all.min.css]
    end

    PHPDoc -.-> Strict
    Strict --> Head
    Head --> Nav
    Nav --> Main
    Main --> Foot
    Foot --> Dynamic
    Head --> BSCSS
    Head --> FACSS
    Nav --> BSJS
```

| Layer | Responsibility | Location |
|-------|----------------|----------|
| **Standards / metadata** | PSR-12, PHP 7.4+, HTML5, CSS3; Joomla target; license, version | PHPDoc lines 1–28 |
| **PHP** | Strict typing policy; trivial output | Lines 30–31, 85 |
| **Structure** | Semantic regions, Bootstrap grid | Lines 32–91 |
| **Styling / behavior** | Layout, navbar collapse, icons | Bootstrap + FA classes; BS JS at end of `body` |

---

## 5. `fpa-en.php` component map

### 5.1 PHP preamble

```php
declare(strict_types=1);
```

- **Purpose:** Enforce strict argument/return types for any future functions defined or called from this file.
- **Compatibility:** Valid on PHP 7.4 through current stable 8.x.
- **Note:** Closing `?>` before HTML is acceptable for mixed files; omitting the closing tag in pure-PHP includes remains PSR-12 best practice elsewhere.

### 5.2 Document head

| Element | Purpose |
|---------|---------|
| `charset=UTF-8` | Unicode text |
| `viewport` + `viewport-fit=cover` | Responsive layout; notched devices |
| `color-scheme: light dark` | Hint for UA/Bootstrap dark-mode behavior |
| `<title>` | **Forum Post Assistant** (browser tab) |
| Bootstrap CSS (jsDelivr) | Layout, navbar, utilities; **SRI** + `crossorigin` |
| Font Awesome CSS (cdnjs 6.5.2) | Icon font; **SRI** + `referrerpolicy="no-referrer"` |

### 5.3 Chrome (persistent UI)

| Region | Bootstrap / a11y | Notes |
|--------|-------------------|--------|
| **Skip link** | `visually-hidden-focusable`, `#main` | Keyboard-accessible bypass |
| **Navbar** | `navbar`, `sticky-top`, `navbar-expand-md`, `collapse` | Brand + 3 placeholder links (`href="#"`) |
| **Main** | `container`, `row`, `col-lg-8` | Placeholder hero copy |
| **Footer** | `mt-auto`, `bg-body-tertiary` | Sticky footer via flex column on `body` |

**Navbar brand:** “Forum Post Assistant” with `fa-screwdriver-wrench` (decorative, `aria-hidden` on icon wrapper).

**Nav items:** Home, About, Contact — icons use `fa-solid`; labels remain visible (icons are supplementary).

### 5.4 Body layout contract

```html
<body class="d-flex flex-column min-vh-100">
```

- **`d-flex flex-column`:** Vertical flex stack.
- **`min-vh-100`:** Full viewport minimum height.
- **`main.flex-grow-1` + `footer.mt-auto`:** Footer pins to bottom when content is short.

---

## 6. External dependencies

| Dependency | Version (pinned) | CDN | Integrity |
|------------|------------------|-----|-----------|
| Bootstrap CSS | 5.3.8 | jsDelivr | `sha384-sRIl4kx…` |
| Bootstrap JS bundle | 5.3.8 | jsDelivr | `sha384-FKyoEFor…` |
| Font Awesome (free) | 6.5.2 | cdnjs | `sha384-PPIZEGYM…` |

**Implications:**

- **Network required** for first paint of styled UI (unless assets are vendored later).
- **Supply chain:** SRI reduces tampering risk; version bumps require new integrity hashes.
- **Font Awesome 6** uses `fa-solid` / `fa-regular` class prefixes (not legacy `fa` alone).

---

## 7. Target environment (documented intent)

From PHPDoc and project naming:

| Constraint | Source |
|------------|--------|
| **CMS** | Joomla! (`@package Joomla!`, `@subpackage ForumPostAssistant`) |
| **PHP** | Minimum **7.4**; avoid syntax/APIs above documented minimum without raising it |
| **Category** | Diagnostic tool |
| **License** | GPL-3.0-or-later |

Deployment architecture (how FPA is invoked inside Joomla — component, plugin, standalone upload) is **not implemented** in this repository yet.

---

## 8. Audit findings

### 8.1 Strengths

1. **Clear standards block** in PHPDoc (PSR-12, PHP 7.4+, HTML5, CSS3).
2. **Pinned CDN versions** with **Subresource Integrity** on Bootstrap and Font Awesome.
3. **WCAG 2.1 Level AA patterns:** skip link, landmarks (`header`/`nav`/`main`/`footer`), `tabindex="-1"` on `main`, `aria-current="page"`, disabled nav without empty `href`s, `:focus-visible` and `prefers-reduced-motion` CSS — see [accessibility.md](accessibility.md).
4. **Responsive navbar** with collapse at `md` breakpoint.
5. **Minimal PHP attack surface** (only `date('Y')` today).
6. **Semantic regions:** `nav`, `main`, `footer`.
7. **Bootstrap-native layout** — no conflicting custom CSS layer.

### 8.2 Gaps and risks

| ID | Severity | Finding | Recommendation |
|----|----------|---------|----------------|
| A1 | Medium | **Monolith** — all layers in one file | Split: `includes/header.php`, `footer.php`, config; or Joomla view templates |
| A2 | Medium | **Placeholder navigation** (About/Contact disabled until routes exist) | Wire to real routes or Joomla `Route::_()` equivalents; keep `aria-disabled` pattern for unreleased items |
| A3 | Medium | **CDN dependency** | Document offline install; optional vendored `assets/` + CSP |
| A4 | Low | **No Content-Security-Policy** | Define CSP at server/Joomla level when deploying |
| A5 | Low | **No CSRF/form patterns** | Add when forms POST diagnostic data |
| A6 | Low | **Single locale file** | Plan `fpa-xx.php` or translation catalog |
| A7 | Info | **No automated tests** | Add PHPUnit smoke test or HTTP snapshot when logic grows |
| A8 | Info | **PHPDoc vs visible branding** | PHPDoc says “Forum Post Assistant”; ensure product naming is consistent across title, navbar, footer, and docs |
| A9 | Info | **Mixed PHP/HTML** | As logic grows, prefer templates or Joomla layouts over large inline blocks |

### 8.3 Security posture (current)

| Topic | Status |
|-------|--------|
| User input | None processed |
| XSS | Only static HTML + `date('Y')` (numeric year string) |
| SQL / files | N/A |
| Authentication | N/A |
| Secrets in repo | None observed |

When diagnostic output displays **server/environment data**, escape all dynamic values (`htmlspecialchars(..., ENT_QUOTES, 'UTF-8')`) and avoid leaking paths/secrets.

### 8.4 Standards compliance snapshot

| Standard | Claimed | Observed |
|----------|---------|----------|
| PSR-12 | PHPDoc | PHP block is minimal; HTML uses tabs — run PHPCS with project rules when CI exists |
| HTML5 | Yes | `<!DOCTYPE html>`, semantic elements |
| PHP 7.4+ | Yes | `declare(strict_types=1);`, no 8-only syntax |
| Bootstrap | 5.3.8 | Matches current Bootstrap 5.3 line |

---

## 9. Recommended evolution (architecture roadmap)

```mermaid
flowchart LR
    subgraph now [Now]
        EN[fpa-en.php shell]
    end

    subgraph next [Near term]
        INC[PHP includes / partials]
        ASSETS[Vendored or built assets]
        CFG[Version + CDN config single source]
    end

    subgraph joomla [Joomla integration]
        COM[Component or system plugin entry]
        VIEWS[MVC views per screen]
        LANG[ini language files]
    end

    EN --> INC
    EN --> ASSETS
    INC --> CFG
    INC --> COM
    COM --> VIEWS
    VIEWS --> LANG
```

| Phase | Deliverable |
|-------|-------------|
| **1** | Extract header, footer, CDN partials; centralize version constants |
| **2** | Add diagnostic sections in `main`; sanitize all dynamic output |
| **3** | Joomla package structure (`com_forumpostassistant` or equivalent), routing, ACL |
| **4** | Additional locales; optional asset build (no CDN) for locked-down hosts |

---

## 10. File reference (quick)

| Lines (approx.) | Section |
|-----------------|---------|
| 1–31 | PHPDoc + `strict_types` |
| 32–41 | `<head>` meta + CDN |
| 42–68 | Skip link + sticky navbar |
| 70–81 | Main content placeholder |
| 83–87 | Footer + dynamic year |
| 89 | Bootstrap bundle JS |

---

## 11. Related links

- Project: [ForumPostAssistant/FPA on GitHub](https://github.com/ForumPostAssistant/FPA)
- Documentation: [forumpostassistant.github.io/docs](https://forumpostassistant.github.io/docs/)
- Bootstrap 5.3 CDN: [Getting started](https://getbootstrap.com/docs/5.3/getting-started/introduction/)
- Font Awesome 6: [cdnjs font-awesome](https://cdnjs.com/libraries/font-awesome)

---

## 12. Document maintenance

Update this file when:

- New PHP entry points, includes, or Joomla package files are added
- CDN versions or integrity hashes change
- Authentication, forms, or diagnostic data collection are introduced
- Minimum PHP version or deployment model changes
