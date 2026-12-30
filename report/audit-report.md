# Website Security Audit Report (Sample)

**Sample / concept report by Saad Solutions.** Harbor Lane Studio is a fictional
website. All findings, evidence notes and severities below are **illustrative**,
created to show the format and reasoning of a defensive audit. No real website was
tested, and no guarantee of complete safety is made or implied.

## 1. Executive summary

This sample audit reviews the configuration of a fictional small-business website
across seven areas: security headers, SSL/TLS, platform updates and plugins,
backups, sign-in hardening, file permissions and public forms. The illustrative
result is 3 High, 5 Medium and 3 Low findings, plus 1 Pass. The pattern is common
for small sites: the foundations (TLS) are sound, while routine maintenance
(updates, backups, account hygiene) needs attention. Fixing the High items first
removes the most risk for the least effort.

## 2. Scope and method

- Owner-authorised, defensive configuration review only.
- Read-only checks: response headers, TLS settings, version inventory,
  account list, backup schedule, file permissions and form settings.
- No intrusion testing, no attempts to break in, no testing of third-party sites.
- A real engagement confirms written authorisation from the site owner first.

## 3. Findings summary

| ID | Finding | Severity | Area |
|---|---|---|---|
| SEC-01 | Outdated CMS core version | High | Platform |
| SEC-02 | No tested off-site backups | High | Backups |
| SEC-03 | Weak sign-in controls | High | Sign-in hardening |
| SEC-04 | Missing HSTS header | Medium | Security headers |
| SEC-05 | No Content-Security-Policy | Medium | Security headers |
| SEC-06 | Outdated plugins, two unused | Medium | Updates / plugins |
| SEC-07 | Loose file permissions | Medium | File permissions |
| SEC-08 | Contact form without spam protection | Medium | Forms |
| SEC-09 | Session cookie flags incomplete | Low | Security headers |
| SEC-10 | Version information exposed | Low | Platform |
| SEC-11 | Dormant administrator account | Low | Sign-in hardening |
| SEC-12 | TLS configuration modern | Pass | SSL/TLS |

## 4. Detailed findings (illustrative)

### SEC-01 — Outdated CMS core version (High)

- **Area:** Platform
- **Evidence (sample):** Sample evidence: core version two minor releases behind, including published security fixes.
- **Recommendation:** Update core after a tested backup; enable minor auto-updates.
- **Estimated effort:** 1-2 hours

### SEC-02 — No tested off-site backups (High)

- **Area:** Backups
- **Evidence (sample):** Sample evidence: backups exist on the same server only; no restore has ever been tested.
- **Recommendation:** Schedule daily backups stored off-site; test a full restore on staging.
- **Estimated effort:** Half day

### SEC-03 — Weak sign-in controls (High)

- **Area:** Sign-in hardening
- **Evidence (sample):** Sample evidence: administrator accounts without two-step sign-in; sign-in attempts not rate-limited.
- **Recommendation:** Require two-step sign-in for admins; add attempt limits and strong secret rules.
- **Estimated effort:** 1-2 hours

### SEC-04 — Missing HSTS header (Medium)

- **Area:** Security headers
- **Evidence (sample):** Sample evidence: Strict-Transport-Security header not present in response headers.
- **Recommendation:** Add HSTS with a sensible max-age after confirming HTTPS works site-wide.
- **Estimated effort:** 30 minutes

### SEC-05 — No Content-Security-Policy (Medium)

- **Area:** Security headers
- **Evidence (sample):** Sample evidence: no CSP header; script sources are unrestricted by policy.
- **Recommendation:** Draft a CSP in report-only mode, review reports, then enforce.
- **Estimated effort:** Half day

### SEC-06 — Outdated plugins, two unused (Medium)

- **Area:** Updates / plugins
- **Evidence (sample):** Sample evidence: three plugins behind current versions; two inactive plugins still installed.
- **Recommendation:** Update all plugins; remove inactive ones entirely.
- **Estimated effort:** 1 hour

### SEC-07 — Loose file permissions (Medium)

- **Area:** File permissions
- **Evidence (sample):** Sample evidence: upload folder writable and able to run scripts (sample configuration).
- **Recommendation:** Set least-privilege permissions; block script execution in upload folders.
- **Estimated effort:** 1-2 hours

### SEC-08 — Contact form without spam protection (Medium)

- **Area:** Forms
- **Evidence (sample):** Sample evidence: public form with no captcha or honeypot; inbox spam reported by owner (sample).
- **Recommendation:** Add honeypot plus a privacy-friendly captcha; validate and sanitise inputs.
- **Estimated effort:** 1 hour

### SEC-09 — Session cookie flags incomplete (Low)

- **Area:** Security headers
- **Evidence (sample):** Sample evidence: session cookie missing SameSite attribute (sample).
- **Recommendation:** Set Secure, HttpOnly and SameSite on session cookies.
- **Estimated effort:** 30 minutes

### SEC-10 — Version information exposed (Low)

- **Area:** Platform
- **Evidence (sample):** Sample evidence: generator meta tag and readme files reveal exact versions.
- **Recommendation:** Remove version banners and default readme files where the platform allows.
- **Estimated effort:** 30 minutes

### SEC-11 — Dormant administrator account (Low)

- **Area:** Sign-in hardening
- **Evidence (sample):** Sample evidence: one admin account unused for over a year (sample).
- **Recommendation:** Remove or downgrade dormant accounts; review account list quarterly.
- **Estimated effort:** 15 minutes

### SEC-12 — TLS configuration modern (Pass)

- **Area:** SSL/TLS
- **Evidence (sample):** Sample evidence: TLS 1.2 and 1.3 only, valid certificate, automatic renewal enabled.
- **Recommendation:** No action; keep renewal monitoring in place.
- **Estimated effort:** —

## 5. Remediation priorities

1. **Week 1 — Protect:** tested off-site backups, core and plugin updates,
   two-step sign-in for administrators, remove dormant accounts.
2. **Week 2 — Harden:** security headers (HSTS, CSP), cookie flags, file
   permissions, form spam protection, remove version banners.
3. **Week 3 — Verify:** re-check every finding, record what changed, keep
   before/after evidence with the site records.
4. **Ongoing:** monthly update routine, backup restore test each quarter,
   account review each quarter, mini-audit twice a year.

See `docs/remediation-plan.md` for the full timeline.

## 6. Honest limitations

- This sample report describes a fictional site; findings are illustrative.
- A configuration audit reduces known risk. It cannot guarantee complete
  safety, and new weaknesses appear as software and threats change.
- Recommendations must be verified against the live site, hosting setup and
  business needs before changes are made. Always back up before updating.
