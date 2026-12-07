# Security

Security expectations and practices for **Forum Post Assistant (FPA)** v2 rewrite.

**Version:** 2.0.0-alpha.1  
**Audience:** Developers, site administrators, and security reviewers.

---

## 1. Scope and threat model

### 1.1 What FPA is

FPA is a **Joomla! diagnostic tool**. It is meant to help administrators and support staff inspect environment and configuration details relevant to forum support—not to replace Joomla’s core security model.

### 1.2 Current build (alpha shell)

The repository today ships **`fpa-en.php` only**: a static HTML shell with:

- No user input handling
- No authentication or authorization
- No database access
- One dynamic output: `date('Y')` in the footer

**Risk level today:** low, assuming the file is not exposed inappropriately on a production site. Risk increases sharply when diagnostic data collection and display are added.

### 1.3 Intended future use

When diagnostics are implemented, FPA will likely expose **sensitive server and site information** (PHP version, paths, extensions, configuration snippets). Treat FPA as **privileged tooling**:

| Threat | Concern |
|--------|---------|
| **Unauthorized access** | Attackers harvest environment data for targeted exploits |
| **XSS** | Malicious script in echoed configuration or user-supplied values |
| **CSRF** | State-changing actions triggered without admin consent |
| **Information disclosure** | Paths, keys, or credentials in output or error messages |
| **Supply chain** | Compromised CDN or vendored assets alter UI or run script |

---

## 2. Current security posture

| Area | Status (alpha shell) | Notes |
|------|----------------------|--------|
| Authentication | Not implemented | Must be enforced by Joomla ACL / admin-only routes when integrated |
| Authorization | Not implemented | Restrict who can run diagnostics |
| Input validation | N/A | No forms or query parameters yet |
| Output encoding | Minimal | Only `date('Y')`; no user-controlled strings |
| SQL injection | N/A | No database layer |
| File inclusion | N/A | No dynamic includes yet |
| Sessions / cookies | N/A | None in shell |
| Secrets in repo | None expected | Never commit keys, `.env`, or live `configuration.php` excerpts |
| HTTPS | Deployment responsibility | Serve admin and diagnostic URLs over TLS |
| CDN integrity | **SRI enabled** | Bootstrap and Font Awesome use `integrity` attributes — see [CDN and assets](cdn-and-assets.md) |

---

## 3. Deployment guidance

### 3.1 Where to run FPA

- **Development / staging:** Acceptable to preview `fpa-en.php` with the PHP built-in server or a test vhost.
- **Production:** Do **not** leave a standalone diagnostic shell publicly reachable until access controls exist. When integrated with Joomla, run only in contexts allowed by site policy (typically **administrator** or similarly restricted areas).

### 3.2 Web server hardening

- Execute `.php` files through PHP; deny direct access to non-public directories (`includes/`, `docs/`, `.git/`).
- Disable directory listings.
- Keep PHP updated within the supported **7.4+** range documented for the project.
- Do not run FPA (or Joomla) as root; use least-privilege OS users.

### 3.3 File permissions

- PHP files: readable by the web server, not world-writable (commonly `644`).
- Directories: commonly `755`.
- After Joomla packaging, follow Joomla’s recommended permissions for components and media.

### 3.4 Network and CDN

- Current UI depends on **external CDNs** (jsDelivr, cdnjs). Browsers fetch CSS, JS, and Font Awesome webfonts from those origins.
- **SRI** limits impact if a CDN file is tampered with **after** you pinned the hash; you must still trust the CDN at install/upgrade time when you set the hash.
- For high-assurance hosts, **vendor assets locally** — see [CDN and assets — vendoring](cdn-and-assets.md#vendoring-optional).

---

## 4. Content Security Policy (CSP)

FPA does not set CSP headers in PHP today. Configure them at the **web server** or **Joomla** level when deploying.

Example allowances for the **CDN-based** shell (adjust for your origin and vendored layout):

| Directive | Example values |
|-----------|----------------|
| `default-src` | `'self'` |
| `style-src` | `'self'` `https://cdn.jsdelivr.net` `https://cdnjs.cloudflare.com` |
| `script-src` | `'self'` `https://cdn.jsdelivr.net` |
| `font-src` | `'self'` `https://cdnjs.cloudflare.com` |
| `img-src` | `'self'` `data:` |
| `connect-src` | `'self'` (tighten; add only if diagnostics use `fetch`/XHR) |
| `frame-ancestors` | `'self'` or deny framing (`'none'`) for admin UIs |

Avoid `unsafe-inline` for scripts when possible; prefer nonces or hashes if inline script is required later.

Full CSP notes: [cdn-and-assets.md](cdn-and-assets.md#content-security-policy-csp).

---

## 5. Secure development practices

### 5.1 Output encoding (XSS prevention)

Any dynamic value placed in HTML must be escaped for the **HTML body** context unless you use a vetted templating layer that auto-escapes:

```php
echo htmlspecialchars($value, ENT_QUOTES, 'UTF-8');
```

| Context | Approach |
|---------|----------|
| HTML text / attributes | `htmlspecialchars(..., ENT_QUOTES, 'UTF-8')` |
| JavaScript string | Do not build JS from PHP strings; use `json_encode` with appropriate flags if unavoidable |
| URL in `href` | Validate scheme/host; use `rawurlencode` for query parts |

Never echo raw:

- `$_GET`, `$_POST`, `$_SERVER` values without filtering and encoding
- Database rows or file contents from untrusted paths
- Joomla configuration values that may contain secrets

### 5.2 What not to display

Redact or omit from diagnostic output where possible:

- Database passwords and salts
- `secret`, `password`, `token`, `key` fields from `configuration.php` or `.env`
- Private API keys and SMTP credentials
- Full filesystem paths if policy requires abstraction (or show only basename)
- Session identifiers and cookie values

Prefer **boolean or version summaries** (“SSL enabled: yes”) over raw config dumps.

### 5.3 Input and forms (future)

When adding POST actions (e.g. “run diagnostic”, “export report”):

- Require **authenticated admin** context via Joomla APIs.
- Use **CSRF tokens** (Joomla `Session::getFormToken()` / `HTMLHelper::_('form.token')` patterns).
- Validate and allow-list actions; never pass user input to `include`, `exec`, `shell_exec`, or arbitrary file paths.
- Rate-limit or log repeated runs if abuse is a concern.

### 5.4 File operations (future)

- Read only from explicit allow-listed paths.
- Do not write uploads to executable directories.
- Reject path traversal (`../`) in any user-influenced path segment.

### 5.5 Dependencies

- Pin CDN **versions** and **SRI** hashes; verify hashes when upgrading — [CDN and assets](cdn-and-assets.md#upgrading-a-dependency).
- When Composer is introduced, commit lock files and review dependency advisories.

### 5.6 Error handling

- Disable `display_errors` in production; log errors server-side.
- Do not leak stack traces, paths, or SQL to end users in diagnostic UI.

---

## 6. Joomla integration (planned)

When FPA is packaged as a Joomla extension:

| Control | Recommendation |
|---------|----------------|
| **ACL** | Define granular permissions (e.g. who can view vs. export diagnostics) |
| **Entry point** | Register routes only under administrator (or explicit front-end policy) |
| **Session** | Rely on Joomla session and user identity APIs |
| **CSRF** | Use Joomla form tokens for state-changing requests |
| **Updates** | Distribute via trusted channels; verify package signatures if used |

Document the chosen ACL matrix in this file when the component manifest exists.

---

## 7. Reporting vulnerabilities

If you discover a security issue in Forum Post Assistant:

1. **Do not** open a public GitHub issue with exploit details until coordinated disclosure is agreed.
2. Contact the maintainers via the channels listed on [ForumPostAssistant/FPA](https://github.com/ForumPostAssistant/FPA) (security policy or support contact when published).
3. Include affected version, reproduction steps, and impact assessment.

We will acknowledge reports and work on fixes according to severity.

---

## 8. Security checklist

### Administrators (deploying today’s shell)

- [ ] FPA URL is not unintentionally public on production
- [ ] PHP 7.4+ and Joomla are patched
- [ ] HTTPS enabled for admin access
- [ ] CDN or vendored assets match documented versions and SRI

### Developers (adding diagnostics)

- [ ] All dynamic HTML output is escaped
- [ ] Secrets and credentials never appear in output
- [ ] Admin authentication and ACL enforced
- [ ] CSRF protection on POST actions
- [ ] CSP considered for CDN vs. local assets
- [ ] Error display off in production
- [ ] Security impact noted in changelog for sensitive changes

---

## 9. Related documentation

- [Accessibility (WCAG 2.1 AA)](accessibility.md)
- [Architecture — security posture](architecture.md#83-security-posture-current)
- [Installation — security notes](installation.md#security-notes-current-build)
- [CDN and assets](cdn-and-assets.md)
- [Development — dynamic output](development.md#dynamic-output)
