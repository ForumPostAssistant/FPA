# Installation

This guide covers running **Forum Post Assistant (FPA)** v2 rewrite builds on a PHP-capable host. Full Joomla component installation is **not yet packaged** in this repository; today you deploy or preview the locale shell (`fpa-en.php`).

**Version:** 2.0.0-alpha.1

---

## Requirements

| Requirement | Details |
|-------------|---------|
| **PHP** | 7.4 or newer (8.x supported) |
| **Web server** | Apache, nginx, IIS, or PHP built-in server for development |
| **CMS (target)** | Joomla! — all known versions that run on PHP 7.4+ |
| **Browser** | Modern browser with JavaScript enabled (Bootstrap navbar collapse) |
| **Network** | Outbound HTTPS to CDNs for Bootstrap and Font Awesome (see [CDN and assets](cdn-and-assets.md)) |

### PHP extensions

No special extensions are required for the current shell. Future diagnostic features may require common extensions (e.g. `json`, `mbstring`); document those when added.

Verify PHP version:

```bash
php -v
```

---

## Local development install

1. Clone or copy this repository to a directory on your machine.
2. From the repository root:

   ```bash
   php -S localhost:8080
   ```

3. Visit `http://localhost:8080/fpa-en.php`.

Syntax check (optional):

```bash
php -l fpa-en.php
```

---

## Deploying on a shared PHP host

1. Upload `fpa-en.php` (and future related files) to a web-accessible directory.
2. Ensure the file is executed as PHP (not served as plain text).
3. Restrict directory listing and block access to non-public paths if you add `includes/` later.
4. Confirm CDNs are reachable from the server and end-user browsers (some hosts block outbound requests; users still need CDN access in the browser for current builds).

### File permissions

- PHP files: typically `644` (readable by web server user).
- Directories: typically `755`.
- Do not make PHP files world-writable.

---

## Joomla! deployment (planned)

The v2 rewrite is intended to integrate with Joomla as a diagnostic tool (`@subpackage ForumPostAssistant`). When a formal package exists, installation will likely follow standard Joomla patterns:

1. Install via **Extensions → Install** (upload package ZIP), or
2. Deploy files into the appropriate `components/`, `plugins/`, or `modules/` tree per the package manifest.

Until that package is published in this repo:

- Treat `fpa-en.php` as a **standalone preview shell**.
- Do not rely on this file alone for production diagnostics on a live site.

Update this section when `com_forumpostassistant` (or equivalent) is added.

---

## Post-install checks

| Check | Expected |
|-------|----------|
| Page loads without PHP errors | HTML shell visible |
| Navbar brand | “Forum Post Assistant” |
| Sticky navbar | Stays at top when scrolling |
| Mobile menu | Toggler expands/collapses nav |
| Icons | Font Awesome icons visible |
| Footer year | Current year via PHP `date('Y')` |
| Skip link | Tab to “Skip to content”; focus moves to main content |
| Keyboard nav | All links and toggler operable; focus ring visible |
| CDN blocked | Unstyled page — see [CDN troubleshooting](cdn-and-assets.md#troubleshooting) |

Accessibility verification: [accessibility.md — testing checklist](accessibility.md#5-testing-checklist-level-aa).

---

## Security notes (current build)

- No authentication or forms are implemented yet.
- When displaying server or Joomla configuration data, **escape all output** (`htmlspecialchars(..., ENT_QUOTES, 'UTF-8')`).
- Run FPA only where appropriate for your site policy (often administrator-only once integrated).

See also [Security guide](security.md) and [Architecture — security posture](architecture.md#83-security-posture-current).

---

## Related documentation

- [Development](development.md)
- [CDN and assets](cdn-and-assets.md)
- [Architecture](architecture.md)
