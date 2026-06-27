# R8 · Vibe-Code Rescue — Calm Operating Model

*Verified Jun 2026. How to structure rescue work so it stays calm and productized, not chaotic firefighting.*

## A. The productized shape: audit → fixed-scope fix → retainer

**Stage 1 — Paid audit (flat fee, async, deliverable).** Real and widely practiced:
- Valletta: $199 / $799 / $1,499 by LOC; report + 30-min walkthrough.
- Soatech: €1,500 fixed, 3 days, 12-point scoring; fee credits toward €3,500 fix.
- Codevery: $349 (5 days, report card + Loom); $1,497 audit + 5 fixes.
- ELVT: $1,500, 5 days. Ian Lackey: from $225 + $75 discovery.
- Pattern: written report, severity-ranked (P0–P3), effort per finding, one 30-min walkthrough, fully async. **Realistic solo audit price $350–800 (small) / $800–1,500 (standard SaaS); 3–5 day turnaround.**

**Stage 2 — Fixed-scope remediation tiers.** Afterbuild Labs: $49 audit → $299 triage (48h) → $499 security → $799 integration → $3,999 break-the-loop (2–3 wks) → $7,499 finish-MVP. Kashif Aziz $2–6K full (1–3 wks). Rohit Raj (India) ~$4,500 avg / full 5-category $9–17K. **The audit determines scope before any fixed price; new findings = separate engagement.**

**Stage 3 — Maintenance retainer.** Meetanshi $399–$1,499/mo (ticket-based, 30-day cancel); Codevery $1,500/mo (8 hrs, 1 active request, async, cancel anytime); Afterbuild $1,500–$7,500/mo (most stay 6–12 months). Conversion built into every funnel; structurally sticky.

## B. Launch-readiness audit checklist skeleton (OWASP + 12-factor)
1. Secrets & environment · 2. Auth & session · 3. Authorization & data access (RLS, IDOR, multi-tenant) · 4. Input validation & injection (+ rate limiting) · 5. Third-party integrations (Stripe webhook signatures, idempotency, subscription lifecycle) · 6. Dependency health · 7. Performance & scale (N+1, indexes, pagination) · 8. Deploy & observability (Sentry, uptime, rollback, SSL/OAuth) · 9. Code health (migrations, tests, structured logging) · 10. AI-specific (prompt injection, token cost/loops, prompt versioning).

## C. Calm-fit verdict: YES, with 3 rules
1. **Never start remediation without a paid audit** — the scope-control valve + client qualifier.
2. **No open-ended hourly on fixes — fixed-scope tiers only.** Findings outside scope = new quote.
3. **Define async terms explicitly up front.** One 30-min walkthrough max per engagement; price urgent fixes as a separate "emergency triage" product rather than absorbing fire-drills.

## D. Fast-audit toolkit (margin protection)
Automated (≈10–30 min): npm/pnpm audit, Snyk CLI, Semgrep, gitleaks/trufflehog. AI-assisted (1–3 hrs): CodeRabbit (44% catch rate, low noise), Greptile (higher catch, noisier), Claude Code/Cursor for architecture narrative. **Workflow:** scan → AI architecture map → manual walk of auth/RLS/payment webhook → write report. **~4–6 hrs total for a 10–20K LOC app; at $800 ≈ $130–200/hr.**

*Flagged: solo hour counts inferred from prices + senior rates, not time-tracking data. Sources: `../02-SOURCES-MASTER.md` → Stream R8.*
