---
layout: pov_living
pov: true
title: "Start long-lead cryptographic migrations early, test compatibility in production, and have accountable engineers assess security across connected systems."
id: "engineering/security-and-cryptography"
topic: "engineering"
topic_label: "Engineering"
question: "How should engineering teams prepare for accelerating cybersecurity and post-quantum threats?"
status: "active"
confidence: "medium-high"
position: "Start long-lead cryptographic migrations early, test compatibility in production, and have accountable engineers assess security across connected systems."
implication: "Inventory systems by replacement lead time and prioritize migration mechanisms and production tests for the hardest-to-replace systems. Require engineers to verify security-critical changes and examine how weaknesses can combine across systems."
updated_at: "2026-12-18"
evidence_refreshed_at: "2026-12-18"
has_recent_change: true
counterarguments:
  - "A significant cryptographic threat may not be immediate or widespread, so migration urgency should reflect actual exposure and replacement costs rather than assume an imminent crisis."
conditions_that_change_answer:
  - label: "Replacement lead time"
    detail: "Long procurement or deployment timelines strengthen the case for beginning migration early; short timelines may allow a more staged response."
  - label: "Threat immediacy"
    detail: "Evidence that a threat is practical or widespread would increase urgency; evidence that it remains distant supports prioritization by exposure and cost."
  - label: "Compatibility"
    detail: "Production testing that reveals incompatibilities would make migration mechanisms and phased validation more important."
  - label: "System interdependence"
    detail: "More paths for weaknesses to combine strengthen the need to review security across systems, not only individual components."
open_questions:
  - "Which systems in a given engineering environment have replacement timelines long enough that migration must begin before post-quantum threats become practical?"
evidence:
  - id: "clm-d4ac9b4da0"
    role: "support"
    title: "Interpreting the NSA’s Cryptography Upgrade Warning"
    url: "https://news.ycombinator.com/item?id=50730738"
    domain: "news.ycombinator.com"
    captured_at: "2026-12-03"
    why_it_matters: "It supports early migration even when a threat is significant but not yet immediate or widespread."
  - id: "clm-cb240033ff"
    role: "support"
    title: "Why Post-Quantum Cryptography Migration Should Accelerate"
    url: "https://unmitigatedrisk.com/2026/12/why-the-nsa-wants-you-to-hurry/"
    domain: "unmitigatedrisk.com"
    captured_at: "2026-12-03"
    why_it_matters: "It shows that deadlines and lead time alone may not ensure migration is completed."
  - id: "clm-9b5ab57621"
    role: "support"
    title: "How Connected-Car Security Flaws Enabled Remote Vehicle Control"
    url: "https://shubs.io/unlocking-any-car-from-x-brand-in-most-of-the-world/"
    domain: "shubs.io"
    captured_at: "2026-11-09"
    why_it_matters: "It demonstrates how individually overlooked weaknesses can combine into a more severe security impact."
  - id: "clm-20efc20b81"
    role: "support"
    title: "AI Amplifies Engineering Culture; It Does Not Replace Accountability"
    url: "https://www.iankduncan.com/engineering/2026-11-19-smart-people-who-give-a-shit-use-tools"
    domain: "iankduncan.com"
    captured_at: "2026-11-26"
    why_it_matters: "It grounds the requirement that engineers verify and understand AI-generated security-relevant code."
revisions:
  - version: 7
    date: "2026-12-18"
    change_type: "strengthened"
    summary: "The position is strengthened by evidence that connected weaknesses can compound and that AI-generated code still requires accountable engineering review."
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

A threat need not be imminent to justify action when systems take years to replace: some may require 10–20 years, and even clear deadlines may not ensure migration is completed. Teams should measure compatibility, build migration mechanisms, and exercise them in production rather than wait for a threat to become practical.

Preparation should also account for security as a system property: individually overlooked weaknesses can combine into much greater impact. AI-generated code still requires human verification and understanding; while AI’s potential to uncover unexpected cryptographic weaknesses is a concern raised in the evidence, it is not a reason to treat the threat as certain or immediate.
