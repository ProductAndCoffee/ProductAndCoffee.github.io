---
layout: pov_living
pov: true
title: "Begin long-lead cryptographic migration early, validate it in production, and retain accountable human review across the security system."
id: "engineering/security-and-cryptography"
topic: "engineering"
topic_label: "Engineering"
question: "How should engineering teams prepare for accelerating cybersecurity and post-quantum threats?"
status: "active"
confidence: "medium-high"
position: "Begin long-lead cryptographic migration early, validate it in production, and retain accountable human review across the security system."
implication: "Inventory cryptography-dependent systems by replacement lead time, then test compatibility and migration mechanisms in production. Require people to understand and verify security-critical changes, including AI-generated code, and assess how weaknesses can combine across systems."
updated_at: "2026-12-13"
evidence_refreshed_at: "2026-12-13"
has_recent_change: true
counterarguments:
  - "A significant threat is not necessarily immediate or widespread, so teams should avoid treating future cryptographic risk as an emergency detached from actual timelines."
conditions_that_change_answer:
  - label: "Replacement lead time"
    detail: "The longer a system takes to replace, the earlier migration should begin; short replacement timelines weaken the case for prioritizing it ahead of longer-lead systems."
  - label: "Threat timing"
    detail: "Evidence that a threat is practical or widespread would strengthen the case for faster migration, while a distant or limited threat supports planned rather than emergency action."
  - label: "Production readiness"
    detail: "Poor compatibility or untested migration mechanisms increase the need for staged production exercises before relying on the migration."
  - label: "Security review quality"
    detail: "If AI-generated changes are independently verified and understood, the specific concern about unreviewed code is reduced; absent that accountability, risk increases."
open_questions:
  - "Which cryptography-dependent systems in a given organization have replacement timelines long enough to require migration work to begin now?"
evidence:
  - id: "clm-339913e7de"
    role: "support"
    title: "Interpreting the NSA’s Cryptography Upgrade Warning"
    url: "https://news.ycombinator.com/item?id=50730738"
    domain: "news.ycombinator.com"
    captured_at: "2026-12-03"
    why_it_matters: "The possibility of 10–20-year replacement timelines supports beginning migration well before a threat becomes practical."
  - id: "clm-8f4c4870e2"
    role: "support"
    title: "Why Post-Quantum Cryptography Migration Should Accelerate"
    url: "https://unmitigatedrisk.com/2026/12/why-the-nsa-wants-you-to-hurry/"
    domain: "unmitigatedrisk.com"
    captured_at: "2026-12-03"
    why_it_matters: "It supports measuring compatibility and exercising migration mechanisms in production."
  - id: "clm-9b5ab57621"
    role: "support"
    title: "How Connected-Car Security Flaws Enabled Remote Vehicle Control"
    url: "https://shubs.io/unlocking-any-car-from-x-brand-in-most-of-the-world/"
    domain: "shubs.io"
    captured_at: "2026-11-09"
    why_it_matters: "It demonstrates how separate weaknesses can combine into a greater security impact."
  - id: "clm-20efc20b81"
    role: "support"
    title: "AI Amplifies Engineering Culture; It Does Not Replace Accountability"
    url: "https://www.iankduncan.com/engineering/2026-11-19-smart-people-who-give-a-shit-use-tools"
    domain: "iankduncan.com"
    captured_at: "2026-11-26"
    why_it_matters: "It grounds the need to verify and understand AI-generated code in engineering practice and accountability."
revisions:
  - version: 4
    date: "2026-12-13"
    change_type: "strengthened"
    summary: "The position is strengthened by evidence that long replacement timelines and missed migration deadlines make early, production-tested cryptographic migration prudent."
  - version: 3
    date: "2026-12-11"
    change_type: "strengthened"
    summary: "The core position is unchanged, but evidence that deadlines can fail and that weaknesses compound strengthens the case for production testing and accountable, system-wide review."
  - version: 2
    date: "2026-12-10"
    change_type: "strengthened"
    summary: "The position is strengthened by evidence that deadlines may not deliver migration and that security failures can compound across system weaknesses, reinforcing production testing and accountable review."
  - version: 1
    date: "2026-12-06"
    change_type: "initial"
    summary: "Initial position: the claims support early, testable migration and accountable security practice, while distinguishing long-term preparation from an immediate threat."
---

Post-quantum threats need not be immediate to warrant action: some systems may take 10–20 years to replace, and a clear deadline with substantial lead time has not always ensured migration is completed. Teams should therefore start with long-lead systems, measure compatibility, and exercise migration mechanisms in production rather than treating plans or deadlines as proof of readiness.

Preparation must also address how security failures compound. Individually overlooked weaknesses can combine into a more consequential attack path, while AI-generated code increases risk when merged without verification or understanding. The practical response is system-wide security review with accountable human judgment—not assuming either that every threat is imminent or that automation can take responsibility.
