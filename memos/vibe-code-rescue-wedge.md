# The Vibe-Code Rescue Wedge — Launch-Readiness as a Service

*Prepared 14 Jun 2026 · the current primary recommendation · sharpens The Calm Engine*

> **Origin:** the user's own idea — *"vibe coded mess fixer… we fix what others vibe code and make it launch ready."* Research validated it as the strongest entry of all and it was promoted to the primary face of the calm engine. It is not a third business — it's a sharper edge on the same engine (Decisions Log D7).

---

## The verdict

**Green-light — make this the primary positioning, not a side idea.** Design engineering becomes the underlying capability; *"I make your AI-built app launch-ready"* becomes the headline.

Why it's a better wedge than the generic version:
- **Painkiller, not vitamin.** A broken/insecure AI-built app with a launch deadline is acute pain — clear trigger, budget appears overnight.
- **Same skill stack, better story.** Full-stack build + AI fluency + taste, pointed at an urgent moment instead of an ongoing nicety.
- **Your vibe-coding is the asset, said quietly.** You're fast because you use the same tools; you know exactly how these apps break. Speed + empathy the buyer feels — positioned as senior judgment, never "cleanup crew."

**Naming rule (validated):** externally it's *"prototype → production," "launch-ready," "hardened for real users."* Internally, "vibe-coded mess" is just your ICP description. Never call the client's baby a mess.

---

## 01 · The market is real (documented, not hype)

- **The funnel is enormous and compounding:** Lovable ~8M users / $400M ARR / **100,000+ new projects daily**; Bolt 5M+; Replit 35M; v0 6M devs.
- **They're genuinely broken:** an early-2026 scan of deployed Lovable/Bolt apps found **87% had a High/Critical security finding, 72% leaked API keys, 65% missing database access controls.** Veracode: AI code ~55% security pass rate. CSA: 62% has design flaws.
- **Real public incidents (2025–26):** Base44 (Wiz disclosure), the Tea app Firebase leak, a Replit agent deleting a production database, Moltbook's 1.5M-token exposure.
- **Budget + urgency:** investors now add security to due diligence — a visible lack of controls can kill a deal.

---

## 02 · The competition is thin and beatable

Fewer than ~10 named players; most have no public pricing and vague scope.

- **Triple Minds** — the productized benchmark: $499 audit → $4–8K cleanup → $20K+ enterprise; "120+ codebases."
- **Afterbuild Labs / Codevery / Valletta / Soatech** — confirm the audit→fix→retainer shape works at various price points.
- **Security-only shops** (Lorikeet, Ingram) — pentest/plumbing, no design.

**Your edge stacks three things none of them combine:**
1. **Taste** — launch-ready *and* venture-funded-looking. The field splits into dry security shops and plumbing-only agencies; nobody sells both.
2. **Vibe-coding empathy + speed** — senior judgment that ships, using the same tools the client used.
3. **India cost base** — sit *below* Triple Minds on price and still earn a fat hourly.

---

## 03 · The funnel, with numbers

| Stage | Price | What it is |
|---|---|---|
| **Launch-Readiness Audit** | $300–500 | Async, 3–5 days, report + Loom. The front door. |
| **Fixed-scope fix** | $1.5–5K | Critical-only → full-hardening tiers. |
| **"Keep it healthy" retainer** | $800–1,500/mo | The calm recurring income — **one retainer ≈ ₹1L.** |

Same audit→fix→retainer as the Calm Engine — but the rescue framing is a far sharper hook that *creates* the retainer instead of hoping for it. The rescue gets you in the door on urgency; the retainer keeps you there on calm.

A ~$800 audit is **~4–6 hours** with the right toolkit → ~$150/hr, fully async (report + one 30-min Loom).

---

## 04 · The three rules that keep it calm

Rescue work is *naturally* hectic — urgent, anxious clients, an unknown codebase you can't cleanly scope. Research confirms it can be calm only with three non-negotiable rules:

1. **Never fix without a paid audit first.** The audit is your scope-control valve and client filter (won't pay ~$400 to diagnose = won't pay to fix).
2. **Fixed-scope tiers only — never open-ended hourly** on someone's messy codebase. New findings = a new quote, not scope creep.
3. **Quarantine the urgency.** Sell "emergency triage" as its own priced product (~$299 / 48h) so fire-drills don't leak into your calm.

---

## 05 · The launch-readiness audit — checklist skeleton

Anchored to OWASP Top 10 + 12-factor:

1. **Secrets & environment** — no keys in client bundle/git history; secrets server-side only.
2. **Auth & session** — edge cases (expired links, reset enumeration, session expiry); secure cookie flags; CSRF.
3. **Authorization & data access** — Supabase RLS on every table/op; IDOR checks; multi-tenant isolation at the DB layer.
4. **Input validation & injection** — SQLi, XSS, file uploads, rate limiting on auth/LLM endpoints.
5. **Third-party integrations** — Stripe webhook signature verification, idempotency keys, full subscription lifecycle.
6. **Dependency health** — npm/pip audit, EOL packages, license risks.
7. **Performance & scale** — N+1 queries, missing indexes, pagination, connection pool.
8. **Deploy & observability** — env parity, error tracking (Sentry), uptime monitoring, rollback, SSL/OAuth redirects.
9. **Code health** — migrations tracked, tests on revenue-critical paths, structured logging.
10. **AI-specific (2026)** — prompt-injection vectors, token-cost/unbounded loops, prompt versioning.

**Fast-audit toolkit:** Semgrep + npm audit + gitleaks (≈30 min automated) → Claude Code/Cursor architecture map (30–60 min) → manual walk of auth/RLS/payment webhook (60–90 min) → write report (60–90 min).

---

## 06 · Honest caveat

The rescue itself is one-time, so the recurring calm income lives **entirely in the retainer conversion.** Design the funnel to lead there, and screen hard for clients who accept async terms — get the anxious/call-hungry ones off your plate at the audit stage.

---

## 07 · How it relates to everything else

- It **is** the Calm Engine (D6), with a sharper front door. Same async, same calm rules, same ₹1L-from-one-client math.
- It **funds** the coffee + EUDR Wedge (D2) on protected time, with zero pressure to rush the new market.
- Net: the user's own gut found a better wedge than the full playbook. The recommended next step is to rewrite the offer/sales page around it.

*(Full source list: `../02-SOURCES-MASTER.md`, streams R7–R8.)*
