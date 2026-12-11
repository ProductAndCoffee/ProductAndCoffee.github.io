---
layout: pov_living
pov: true
title: "Start long-lead cryptographic migration now, prove it in production, and keep security accountability human and system-wide."
id: "engineering/security-and-cryptography"
topic: "engineering"
topic_label: "Engineering"
question: "How should engineering teams prepare for accelerating cybersecurity and post-quantum threats?"
status: "active"
confidence: "medium-high"
position: "Start long-lead cryptographic migration now, prove it in production, and keep security accountability human and system-wide."
implication: "Inventory cryptography-dependent systems by replacement lead time, measure compatibility, and exercise migration mechanisms in production. Require accountable review of security-critical AI-generated changes and assess how weaknesses across systems could combine."
updated_at: "2026-12-11"
evidence_refreshed_at: "2026-12-11"
has_recent_change: true
counterarguments:
  - "A significant threat need not be immediate or widespread, so teams should prioritize migration by replacement timelines and evidence rather than treat every system as equally urgent."
conditions_that_change_answer:
  - label: "Replacement lead time"
    detail: "Systems that take many years to replace strengthen the case for starting migration sooner; shorter replacement cycles can support a more staged approach."
  - label: "Compatibility"
    detail: "Measured incompatibilities or migration mechanisms that fail in production would shift effort toward resolving those blockers before broader rollout."
  - label: "Threat evidence"
    detail: "Evidence that cryptographic weaknesses are more practical or widespread would increase urgency; a less immediate threat supports prioritization without abandoning preparation."
open_questions:
  - "Which deployed systems have the longest replacement timelines, and have their post-quantum migration mechanisms been tested successfully in production?"
evidence:
  - id: "clm-339913e7de"
    role: "support"
    title: "Interpreting the NSA’s Cryptography Upgrade Warning"
    url: "https://news.ycombinator.com/item?id=50730738"
    domain: "news.ycombinator.com"
    captured_at: "2026-12-03"
    why_it_matters: "The 10–20-year replacement horizon makes early migration prudent even before a threat is practical."
  - id: "clm-cb240033ff"
    role: "support"
    title: "Why Post-Quantum Cryptography Migration Should Accelerate"
    url: "https://unmitigatedrisk.com/2026/12/why-the-nsa-wants-you-to-hurry/"
    domain: "unmitigatedrisk.com"
    captured_at: "2026-12-03"
    why_it_matters: "The DNSSEC example shows that deadlines and lead time alone may not deliver completed migration."
  - id: "clm-9b5ab57621"
    role: "support"
    title: "How Connected-Car Security Flaws Enabled Remote Vehicle Control"
    url: "https://shubs.io/unlocking-any-car-from-x-brand-in-most-of-the-world/"
    domain: "shubs.io"
    captured_at: "2026-11-09"
    why_it_matters: "It supports assessing how individually overlooked weaknesses can combine into a larger failure."
  - id: "clm-20efc20b81"
    role: "support"
    title: "AI Amplifies Engineering Culture; It Does Not Replace Accountability"
    url: "https://www.iankduncan.com/engineering/2026-11-19-smart-people-who-give-a-shit-use-tools"
    domain: "iankduncan.com"
    captured_at: "2026-11-26"
    why_it_matters: "It links AI-generated code risk to unverified changes and engineering accountability."
revisions:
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

The case for early post-quantum migration is lead time, not certainty that a threat is imminent: some systems may take 10–20 years to replace. The DNSSEC example also warns that even a clear deadline and ample lead time may not complete the work, so teams should measure compatibility and test migration mechanisms in production rather than rely on plans alone.

Preparation should also address how failures compound. Individually overlooked weaknesses can combine into much greater impact, while AI may help uncover cryptographic weaknesses and AI-generated code can create risk when merged without verification or understanding. AI can assist engineering, but it does not replace accountable review.
