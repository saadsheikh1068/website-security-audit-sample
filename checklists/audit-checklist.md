# Reusable Website Security Audit Checklist (Sample)

**Sample checklist by Saad Solutions.** Defensive, owner-authorised review only.
Tick, note evidence, and rate severity (High / Medium / Low / Pass) for each item.

## Platform & updates
- [ ] CMS core on current version; minor auto-updates enabled
- [ ] Theme and all plugins updated; inactive plugins/themes removed
- [ ] No software from unknown or abandoned sources
- [ ] Version banners and default readme files removed where possible

## SSL/TLS
- [ ] Valid certificate, automatic renewal working, expiry monitored
- [ ] TLS 1.2 or newer only; older protocols disabled
- [ ] All pages force HTTPS; no mixed-content warnings

## Security headers
- [ ] Strict-Transport-Security (HSTS) present
- [ ] Content-Security-Policy present (report-only first if new)
- [ ] X-Content-Type-Options: nosniff
- [ ] Referrer-Policy set; frame protection set (X-Frame-Options or CSP)
- [ ] Session cookies: Secure, HttpOnly, SameSite

## Sign-in hardening
- [ ] Two-step sign-in required for administrators
- [ ] Strong, unique sign-in secrets; secret manager in use
- [ ] Sign-in attempts rate-limited; lockout or delay in place
- [ ] Least-privilege accounts; dormant accounts removed
- [ ] Default administrator username changed where the platform allows

## Backups
- [ ] Automatic backups on a schedule that matches how often content changes
- [ ] Backups stored off-site, separate from the web server
- [ ] A full restore has been tested on staging, not just assumed

## File permissions & uploads
- [ ] Least-privilege file and folder permissions
- [ ] Script execution blocked in upload folders
- [ ] Upload file types restricted to what the site genuinely needs

## Forms & public inputs
- [ ] Spam protection (honeypot and/or privacy-friendly captcha)
- [ ] Inputs validated and sanitised; outputs escaped
- [ ] Form notifications go to a monitored inbox
- [ ] No sensitive data collected through ordinary contact forms

## Records
- [ ] Findings logged with severity, evidence and owner
- [ ] Before/after evidence kept for closed findings
- [ ] Next review date agreed (mini-audit twice a year)

*An audit reduces risk; it cannot guarantee complete safety.*
