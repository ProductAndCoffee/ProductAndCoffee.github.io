---
layout: pov_living
pov: true
title: "Start long-lead cryptographic migrations early, test them in production, and preserve accountable human review across interconnected security systems."
id: "engineering/security-and-cryptography"
topic: "engineering"
topic_label: "Engineering"
question: "How should engineering teams prepare for accelerating cybersecurity and post-quantum threats?"
status: "active"
confidence: "medium-high"
position: "Start long-lead cryptographic migrations early, test them in production, and preserve accountable human review across interconnected security systems."
implication: "Inventory cryptography-dependent systems by replacement lead time, then prioritize migration mechanisms and production compatibility tests for the hardest-to-replace systems. Require engineers to understand and verify security-critical changes, including AI-generated code, and review how weaknesses can combine across systems."
updated_at: "2026-12-15"
evidence_refreshed_at: "2026-12-15"
has_recent_change: true
counterarguments:
  - "A significant threat is not necessarily immediate or widespread, so urgency alone does not establish that every system should migrate at once; prioritization should reflect replacement timelines and system exposure."
conditions_that_change_answer:
  - label: "Replacement lead time"
    detail: "The longer a system takes to replace or upgrade, the earlier migration should begin; shorter timelines allow more targeted sequencing."
  - label: "Production compatibility"
    detail: "If testing reveals incompatibilities or migration mechanisms fail in production, teams should prioritize resolving those blockers before broad rollout."
  - label: "Connected-system dependencies"
    detail: "Where weaknesses can chain across infrastructure, credentials, identity, or MFA, teams should assess the system as a whole rather than rank components in isolation."
open_questions:
  - "Which cryptography-dependent systems in a typical engineering organization have replacement timelines long enough that migration must begin now?"
evidence:
  - id: "clm-339913e7de"
    role: "support"
    title: "Interpreting the NSA’s Cryptography Upgrade Warning"
    url: "https://news.ycombinator.com/item?id=50730738"
    domain: "news.ycombinator.com"
    captured_at: "2026-12-03"
    why_it_matters: "The cited 10–20-year replacement timelines make early migration a practical necessity for some systems."
  - id: "clm-cb240033ff"
    role: "support"
    title: "Why Post-Quantum Cryptography Migration Should Accelerate"
    url: "https://unmitigatedrisk.com/2026/12/why-the-nsa-wants-you-to-hurry/"
    domain: "unmitigatedrisk.com"
    captured_at: "2026-12-03"
    why_it_matters: "The DNSSEC example shows that deadlines and lead time alone may not ensure migration is completed."
  - id: "clm-9b5ab57621"
    role: "support"
    title: "How Connected-Car Security Flaws Enabled Remote Vehicle Control"
    url: "https://shubs.io/unlocking-any-car-from-x-brand-in-most-of-the-world/"
    domain: "shubs.io"
    captured_at: "2026-11-09"
    why_it_matters: "It demonstrates that individually overlooked weaknesses can combine into a more serious system-level failure."
  - id: "clm-20efc20b81"
    role: "support"
    title: "AI Amplifies Engineering Culture; It Does Not Replace Accountability"
    url: "https://www.iankduncan.com/engineering/2026-11-19-smart-people-who-give-a-shit-use-tools"
    domain: "iankduncan.com"
    captured_at: "2026-11-26"
    why_it_matters: "It grounds the need for human verification and understanding of AI-generated security-critical code."
revisions:
  - version: 5
    date: "2026-12-15"
    change_type: "strengthened"
    summary: "New evidence reinforces early, production-tested migration and adds clearer support for treating chained weaknesses and AI-assisted changes as accountability concerns."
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

Post-quantum threats need not be immediate to justify action: some systems can take 10–20 years to replace, and the DNSSEC example shows that even a clear deadline and substantial lead time may not be enough to complete migration. Teams should begin with long-lead systems, measure compatibility, and exercise migration mechanisms in production rather than treating plans or deadlines as proof of readiness.

Preparation must also address how security failures compound. Connected-system weaknesses can combine into much greater impact, while AI-generated code is dangerous when merged without understanding or verification. AI may also help uncover unforeseen cryptographic weaknesses, according to one author’s assessment, which strengthens the case for resilience and accountable engineering rather than assuming current controls will remain sufficient.
