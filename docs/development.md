# Development guide

How to work on the **Forum Post Assistant (FPA)** v2 rewrite locally: standards, file layout, and conventions used in `fpa-en.php`.

**Version:** 2.0.0-alpha.1

---

## Prerequisites

- **PHP 7.4+** (CLI and/or built-in server)
- Text editor or IDE with PHP support
- Git (recommended)
- Internet access for CDN assets during UI work (or vendored copies — see [CDN and assets](cdn-and-assets.md))

Optional (when added to the project):

- [PHP_CodeSniffer](https://github.com/PHPCSStandards/PHP_CodeSniffer) with PSR-12 ruleset
- Composer (if/when `composer.json` is introduced)

---

## Repository layout

```
ForumPostAssistant_v2-rewrite/
├── README.md
├── fpa-en.php          # English locale shell (entry point today)
└── docs/
    ├── architecture.md
    ├── installation.md
    ├── development.md   # this file
    ├── accessibility.md
    └── cdn-and-assets.md
```

---

## Running locally

```bash
cd /path/to/ForumPostAssistant_v2-rewrite
php -S localhost:8080
```

Open [http://localhost:8080/fpa-en.php](http://localhost:8080/fpa-en.php).

Lint PHP:

```bash
php -l fpa-en.php
```

---

## Coding standards

These match the **Code standards** block in each file’s PHPDoc.

### PHP

| Rule | Detail |
|------|--------|
| **Style** | [PSR-12](https://www.php-fig.org/psr/psr-12/) |
| **Minimum version** | PHP **7.4** — no syntax or APIs above the documented minimum without updating docs and `@since` notes |
| **Strict types** | `declare(strict_types=1);` immediately after the opening `<?php` in entry files |
| **Closing tag** | Omit `?>` at end of **pure** PHP files; mixed HTML files may close PHP before markup (as in `fpa-en.php`) |
| **Docblocks** | File-level PHPDoc with `@package`, `@version`, `@license`, etc. |

### HTML

- HTML5 doctype and semantic regions (`header`, `nav`, `main`, `footer`).
- `lang` attribute on `<html>` (e.g. `en` for `fpa-en.php`).
- Descriptive `<title>` and `meta name="description"` per page.

### CSS

- Prefer **Bootstrap 5** utilities and components.
- Avoid large custom stylesheets unless Bootstrap cannot cover the need.
- Document CDN version changes in [cdn-and-assets.md](cdn-and-assets.md).
- Accessibility-related CSS (focus outlines, `prefers-reduced-motion`) may live in a small `<style>` block in locale shells — see [accessibility.md](accessibility.md).

### Accessibility (WCAG 2.1 Level AA)

All user-facing UI must meet **[WCAG 2.1 Level AA](https://www.w3.org/TR/WCAG21/)**. Full policy, patterns, and testing: **[accessibility.md](accessibility.md)**.

Minimum for new `fpa-*.php` shells:

| Requirement | Implementation |
|-------------|----------------|
| Skip link | Link to `#main` before chrome |
| Landmarks | `header` → `nav`, `main`, `footer` |
| Skip target | `main` with `id="main"` and `tabindex="-1"` |
| Page language | `<html lang="…">` |
| Current page | `aria-current="page"` on active nav link |
| Unavailable nav | `<span class="nav-link disabled" aria-disabled="true">`, not `href="#"` |
| Focus visible | `:focus-visible` styles (do not remove without replacement) |
| Decorative icons | `aria-hidden="true"` when text label is present |
| Headings | One `h1` per page; no skipped levels |
| Contrast | 4.5:1 normal text; 3:1 large text and UI — verify with a checker |

Run the [accessibility testing checklist](accessibility.md#5-testing-checklist-level-aa) before merging UI changes.

---

## PHPDoc conventions

Use a **summary line** first, then an optional description, then tags:

```php
/**
 * Short one-line summary of the file.
 *
 * Longer description or code standards list.
 *
 * @package Joomla!
 * @subpackage ForumPostAssistant
 * @since 2.0.0
 * @version 2.0.0-alpha.1
 * @license GPL-3.0-or-later https://www.gnu.org/licenses/gpl-3.0-standalone.html
 */
```

| Tag | Usage |
|-----|--------|
| `@version` | SemVer; pre-release: `2.0.0-alpha.1` |
| `@since` | Version when introduced |
| `@license` | SPDX id + license URL |
| `@author` | Repeat for multiple authors |
| `@internal` | **Only** for non-public API — not for platform support lists (use description text) |

---

## Adding a new locale shell

Convention: `fpa-{locale}.php` (e.g. `fpa-de.php`, `fpa-fr.php`).

1. Copy `fpa-en.php` to the new filename.
2. Set `<html lang="...">` and translated strings (title, navbar, main, footer).
3. Update the file PHPDoc summary to name the locale.
4. Keep CDN `<link>` / `<script>` blocks identical unless a locale needs different assets (unlikely).
5. Run `php -l` on the new file.
6. Document the locale in this file and in `README.md` when stable.

Future: Joomla `.ini` language files may replace duplicated PHP shells.

---

## UI structure (Bootstrap)

Current shell patterns in `fpa-en.php`:

| Pattern | Classes / IDs |
|---------|----------------|
| Sticky navbar | `header` → `nav.navbar.sticky-top`, collapse `#fpaNavbar` |
| Full-height layout | `body.d-flex.flex-column.min-vh-100`, `main.flex-grow-1`, `footer.mt-auto` |
| Main landmark | `#main` with `tabindex="-1"` for skip-link focus |
| Content width | `container` → `row` → `col-lg-8` |
| Icons | Font Awesome 6: `fa-solid`, `fa-regular`; decorative icons `aria-hidden` |

Navbar toggler requires Bootstrap’s bundle JS at the end of `body`.

---

## Dynamic output

Today only the footer year is dynamic:

```php
<?php echo date('Y'); ?>
```

When adding diagnostic output:

- Escape for HTML context: `htmlspecialchars($value, ENT_QUOTES, 'UTF-8')`.
- Never echo raw paths, keys, or passwords.
- Prefer structured sections (cards, tables) using Bootstrap components.

Full guidance: [Security — output encoding](security.md#51-output-encoding-xss-prevention).

---

## Branching and commits

No project-specific Git workflow is enforced yet. Suggested practice:

- Small, focused commits.
- Mention doc/CDN updates in commit messages when versions change.
- Do not commit secrets (`.env`, credentials).

---

## Related documentation

- [Accessibility (WCAG 2.1 AA)](accessibility.md)
- [Architecture](architecture.md)
- [Installation](installation.md)
- [CDN and assets](cdn-and-assets.md)
