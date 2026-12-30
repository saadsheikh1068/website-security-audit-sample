# Remediation Plan (Sample)

**Sample plan by Saad Solutions** for the fictional Harbor Lane Studio audit.
Times are illustrative for a small business website and depend on hosting,
site size and how far behind updates are.

## Week 1 — Protect (High severity first)
| Task | Finding | Owner action |
|---|---|---|
| Set up daily off-site backups and test a restore | SEC-02 | Approve storage; confirm restore test result |
| Update CMS core and all plugins | SEC-01, SEC-06 | Approve a maintenance window |
| Remove inactive plugins and dormant admin account | SEC-06, SEC-11 | Confirm nothing depends on them |
| Require two-step sign-in for administrators | SEC-03 | Each admin enrols their device |

## Week 2 — Harden (Medium and Low)
| Task | Finding | Notes |
|---|---|---|
| Add HSTS header | SEC-04 | Only after HTTPS is confirmed site-wide |
| Draft CSP in report-only mode, then enforce | SEC-05 | Review reports for a few days first |
| Fix file permissions; block scripts in uploads | SEC-07 | Test media uploads afterwards |
| Add form spam protection | SEC-08 | Honeypot plus privacy-friendly captcha |
| Cookie flags and version-banner tidy-up | SEC-09, SEC-10 | Quick wins, low risk |

## Week 3 — Verify
- Re-run the checklist (`checklists/audit-checklist.md`) item by item.
- Record before/after evidence for every closed finding.
- Agree the ongoing routine and who owns each task.

## Ongoing routine
- **Monthly:** core/plugin/theme updates; check backup success messages.
- **Quarterly:** test a backup restore; review user accounts and permissions.
- **Twice a year:** mini-audit of headers, TLS, forms and file permissions.
- **Always:** back up before updates; never share sign-in secrets in chat or
  plain documents; use a reputable secret manager.

## Honest note
This plan reduces known risk in a sensible order. It cannot guarantee complete
safety, and it does not replace keeping software updated month after month.
