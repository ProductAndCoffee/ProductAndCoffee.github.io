---
layout: pov_living
pov: true
title: "Begin long-lead cryptographic migrations now, validate compatibility in production, and keep accountable engineers reviewing interconnected security risks."
id: "engineering/security-and-cryptography"
topic: "engineering"
topic_label: "Engineering"
question: "How should engineering teams prepare for accelerating cybersecurity and post-quantum threats?"
status: "active"
confidence: "medium-high"
position: "Begin long-lead cryptographic migrations now, validate compatibility in production, and keep accountable engineers reviewing interconnected security risks."
implication: "Inventory systems by replacement lead time and prioritize migration mechanisms and production tests for the hardest-to-replace systems. Require engineers to verify security-critical changes and assess how weaknesses can combine across systems."
updated_at: "2026-12-15"
evidence_refreshed_at: "2026-12-15"
has_recent_change: true
counterarguments:
  - "A significant threat is not necessarily immediate or widespread, and migration still requires compatibility testing; treating every system as equally urgent could misallocate effort."
conditions_that_change_answer:
  - label: "Replacement lead time"
    detail: "The longer a system takes to replace, the earlier migration should begin; short replacement timelines may allow a more staged approach."
  - label: "Compatibility results"
    detail: "Production testing that reveals incompatibilities should shift effort toward migration mechanisms and staged validation before broader deployment."
  - label: "Threat immediacy"
    detail: "Evidence of a practical, near-term threat would strengthen the case for accelerated migration; a distant threat may support prioritization by exposure and lead time rather than blanket urgency."
open_questions:
  - "Which cryptography-dependent systems in a given organization have replacement timelines long enough that migration must begin now?"
evidence:
  - id: "clm-8f4c4870e2"
    role: "support"
    title: "Why Post-Quantum Cryptography Migration Should Accelerate"
    url: "https://unmitigatedrisk.com/2026/12/why-the-nsa-wants-you-to-hurry/"
    domain: "unmitigatedrisk.com"
    captured_at: "2026-12-03"
    why_it_matters: "It supports building migration mechanisms and exercising compatibility in production."
  - id: "clm-d4ac9b4da0"
    role: "support"
    title: "Interpreting the NSA’s Cryptography Upgrade Warning"
    url: "https://news.ycombinator.com/item?id=50730738"
    domain: "news.ycombinator.com"
    captured_at: "2026-12-03"
    why_it_matters: "It grounds early migration in long procurement and deployment timelines despite threats not being immediate."
  - id: "clm-9b5ab57621"
    role: "support"
    title: "How Connected-Car Security Flaws Enabled Remote Vehicle Control"
    url: "https://shubs.io/unlocking-any-car-from-x-brand-in-most-of-the-world/"
    domain: "shubs.io"
    captured_at: "2026-11-09"
    why_it_matters: "It supports reviewing how multiple individually overlooked weaknesses can combine into a larger compromise."
  - id: "clm-20efc20b81"
    role: "support"
    title: "AI Amplifies Engineering Culture; It Does Not Replace Accountability"
    url: "https://www.iankduncan.com/engineering/2026-11-19-smart-people-who-give-a-shit-use-tools"
    domain: "iankduncan.com"
    captured_at: "2026-11-26"
    why_it_matters: "It supports requiring engineers to verify and understand security-critical AI-generated code."
revisions:
  - version: 6
    date: "2026-12-15"
    change_type: "strengthened"
    summary: "The position is strengthened by evidence that security weaknesses can compound across systems and that AI-generated code requires verification and accountable review."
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

A threat need not be imminent to demand action: some systems may take 10–20 years to replace, so waiting for practical exploitation could leave too little time. Early migration should be paired with compatibility measurement and production testing; even a clear deadline and ample lead time may not ensure the work gets done.

Preparation must also address how security failures compound. A chain of overlooked weaknesses can enable much greater harm than any single flaw, while AI may help uncover unexpected cryptographic weaknesses and can produce dangerous code if merged without understanding or verification. The durable response is disciplined engineering and accountable human review, not assuming tools or isolated fixes will secure the whole system.
