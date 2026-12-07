# CDN and assets

External stylesheets and scripts used by `fpa-en.php`. Versions are **pinned** with **Subresource Integrity (SRI)** to reduce supply-chain risk.

**Version:** 2.0.0-alpha.1

---

## Current pins

| Library | Version | File | CDN |
|---------|---------|------|-----|
| Bootstrap (CSS) | 5.3.8 | `bootstrap.min.css` | jsDelivr |
| Bootstrap (JS) | 5.3.8 | `bootstrap.bundle.min.js` | jsDelivr |
| Font Awesome Free | 6.5.2 | `all.min.css` | cdnjs |

### Bootstrap 5.3.8 (jsDelivr)

**CSS** — in `<head>`:

```html
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-sRIl4kxILFvY47J16cr9ZwB07vP4J8+LH7qKQnuqkuIAvNWLzeN8tE5YBujZqJLB" crossorigin="anonymous">
```

**JS bundle** (includes Popper) — before closing `</body>`:

```html
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/js/bootstrap.bundle.min.js" integrity="sha384-FKyoEForCGlyvwx9Hj09JcYn3nv7wiPVlz7YYwJrWVcXK/BmnVDxM+D2scQbITxI" crossorigin="anonymous"></script>
```

Official reference: [Bootstrap 5.3 — Introduction](https://getbootstrap.com/docs/5.3/getting-started/introduction/)

### Font Awesome 6.5.2 (cdnjs)

**CSS** — in `<head>`:

```html
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css" integrity="sha384-PPIZEGYM1v8zp5Py7UjFb79S58UeqCL9pYVnVPURKEqvioPROaVAJKKLzvH2rDnI" crossorigin="anonymous" referrerpolicy="no-referrer">
```

Icon classes in markup: `fa-solid fa-*`, `fa-regular fa-*`.

Library index: [cdnjs — font-awesome](https://cdnjs.com/libraries/font-awesome)

---

## Why CDN (for now)

- No build step required for the shell.
- Fast iteration for layout and navbar behavior.
- Matches Bootstrap and Font Awesome documentation examples.

Trade-off: hosts or browsers without CDN access see an unstyled or partially styled page.

---

## Upgrading a dependency

When bumping Bootstrap or Font Awesome:

1. Choose a **specific version** (avoid floating `@latest` in production).
2. Copy new `<link>` / `<script>` URLs from official docs or cdnjs.
3. **Recompute SRI** for each changed file:

   ```bash
   curl -sS "URL_TO_FILE" | openssl dgst -sha384 -binary | openssl base64 -A
   ```

   Prefix the output with `sha384-` in the `integrity` attribute.

4. Update **every** locale PHP file that embeds those tags (today: `fpa-en.php`).
5. Update this document and [architecture.md](architecture.md).
6. Smoke-test: navbar collapse, icons, layout, dark/light if used.

---

## Vendoring (optional)

For air-gapped or CDN-restricted hosts:

1. Download the same versions into e.g. `assets/vendor/bootstrap/5.3.8/` and `assets/vendor/font-awesome/6.5.2/`.
2. Point `<link>` and `<script>` to local paths relative to the site root.
3. Remove or adjust SRI if you serve files from your own origin (SRI is optional for same-origin assets but can still be used if hashes are maintained).
4. Ensure Font Awesome **webfonts** are deployed (`webfonts/` under the FA package) or icons will not render.

Document the vendored layout in [installation.md](installation.md) when adopted.

---

## Content Security Policy (CSP)

If the host sends a CSP header, allow at minimum:

| Directive | Typical sources (CDN build) |
|-----------|----------------------------|
| `style-src` | `'self'` `https://cdn.jsdelivr.net` `https://cdnjs.cloudflare.com` |
| `script-src` | `'self'` `https://cdn.jsdelivr.net` |
| `font-src` | `'self'` `https://cdnjs.cloudflare.com` (Font Awesome webfonts) |
| `img-src` | `'self'` `data:` (as needed) |

Adjust when vendoring locally (`'self'` only).

---

## Troubleshooting

| Symptom | Likely cause | Action |
|---------|--------------|--------|
| Unstyled HTML, default browser fonts | Bootstrap CSS blocked or SRI mismatch | Check browser Network tab; verify URL and `integrity` hash |
| Navbar toggler does nothing | Bootstrap JS blocked or error | Confirm bundle script loads; check console |
| Missing icons (squares/boxes) | Font Awesome CSS or webfonts blocked | Verify `all.min.css` and `font-src` CSP |
| SRI error in console | File changed on CDN or wrong hash | Recompute integrity for exact URL |
| Works locally, fails on server | Server blocks outbound HTTPS | Vendor assets or allow CDN domains |

---

## Related documentation

- [Architecture — external dependencies](architecture.md#6-external-dependencies)
- [Security — CSP and CDN](security.md#4-content-security-policy-csp)
- [Development](development.md)
- [Installation](installation.md)
