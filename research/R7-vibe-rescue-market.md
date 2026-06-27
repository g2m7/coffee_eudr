# R7 · Vibe-Code Rescue — Market Verification

*Verified Jun 2026. Is there real paying demand to make AI-built apps launch-ready, and who already does it?*

## A. Demand verdict: REAL — with hard numbers

**The funnel (HARD EVIDENCE):** Lovable 8M users / $400M ARR / **100,000+ new projects daily** ($6.6B val, Dec 2025); Bolt 5M+ users / $40M ARR; Replit 35M users ($9B val, Mar 2026); v0 6M devs. Vibe-coding market $2.96B (2025).

**Systemic security problem (HARD EVIDENCE):** PreBreach scan of 40+ deployed Lovable/Bolt apps — 87% ≥1 High/Critical finding, 72% exposed secrets, 65% missing Supabase RLS, 58% no rate limiting, 45% unauth'd endpoints (median CVSS 7.8; prebreach.dev, 20 Feb 2026). Veracode: AI code ~55% security pass rate. CSA (2025): 62% of AI code has flaws.

**Documented incidents (HARD EVIDENCE):** Base44 (Wiz, 29 Jul 2025); Lovable chat/source exposure (Feb–Apr 2026); Tea app Firebase leak (1M+ messages, selfies, IDs); Replit agent deleted a production DB; Moltbook exposed 1.5M tokens / 35k emails. A 2025 scan of 5,600 vibe-coded apps: 2,000+ vulns, 400+ secrets, 175 PII exposures.

**Marketplace (SOFT SIGNAL):** services report weekly inbound from founders "stuck after Lovable/Bolt"; "Vibe Coding Rescue" coined as a category.

## B. Named competitors
- **Triple Minds** (tripleminds.co, May 2026) — productized benchmark: **$499 audit (5 days) → $4–8K cleanup → $20K+ enterprise**; "120+ codebases"; named case studies.
- **VibeProz** (Aug 2025) — India-origin, 150+ engineers; no public pricing.
- **Lorikeet Security** (Feb 2026) — pentest for Lovable/Bolt; "a few thousand dollars."
- **Ingram.tech** (Feb 2026) — SAST/SCA + pentest, one-week audit + plan.
- **Joistic / Outsourcify / Rubico / Fively** — agencies in the space; mostly no public pricing.
- **ZeriFlow** (May 2026) — automated scanner from $29/mo (tool, not service).

**Crowding: EMERGING, not crowded.** <10 named; most unpriced/vague or agencies pivoting. Triple Minds the only fully productized + priced. A solo Indian operator at 30–50% of Western rates with a published fixed-price audit is well positioned.

## C. Pricing & packaging
Audit-first dominates. Triple Minds $499 audit → $4–8K cleanup. Production hardening ≈ "8–12 hours of focused work" → implies $1,200–3,000 professional version. Triple Minds frames cleanup $4–8K vs full rebuild $40–150K (the main sales argument). WTP is real: founders with paying users + investor pressure pay to avoid breach cost / DD failure.

## D. Audit-first & retainer conversion
Audit-first is the norm (Triple Minds free call → 5-day written audit → roadmap; A2Z week-1 diagnostic). NDA/access norms standard (private repo, branch you own, read-only/staging default, revocable). Retainer conversion built into every funnel (post-rescue trust + live dependency) — no hard conversion-rate data found, but structurally sticky.

**Bottom line:** demand structurally real, incident-documented, growing faster than the supply of credible fixers; Western competition thin, mostly unproductized and expensive. Strong opening for a priced, audit-first solo.

*Flagged unverified: Upwork/Reddit post volumes; competitor traction claims; retainer conversion rates. Sources: `../02-SOURCES-MASTER.md` → Stream R7.*
