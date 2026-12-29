---
layout: pov_living
pov: true
title: "Treat cryptographic migration and security verification as long-lead, accountable engineering work—not a deadline-driven retrofit."
id: "engineering/security-and-cryptography"
topic: "engineering"
topic_label: "Engineering"
question: "How should engineering teams prepare for accelerating cybersecurity and post-quantum threats?"
status: "active"
confidence: "medium-high"
position: "Treat cryptographic migration and security verification as long-lead, accountable engineering work—not a deadline-driven retrofit."
implication: "Inventory cryptographic dependencies and replacement lead times, then prioritize hard-to-change systems and build migration mechanisms that are exercised in production. Require review of security-critical changes and assess how weaknesses across connected systems can combine."
updated_at: "2026-12-29"
evidence_refreshed_at: "2026-12-29"
has_recent_change: true
counterarguments:
  - "The threat may not be immediate or widespread, and the evidence does not establish when AI or quantum advances will make cryptographic weaknesses practical; premature migration could divert effort from nearer-term risks."
conditions_that_change_answer:
  - label: "Replacement lead time"
    detail: "Long procurement or deployment timelines strengthen the case for starting migration early; short, reversible replacement paths reduce the urgency."
  - label: "Compatibility evidence"
    detail: "Production testing that exposes broad incompatibility or operational risk should shift effort toward staged migration mechanisms and targeted prioritization."
  - label: "Threat evidence"
    detail: "Evidence that cryptographic weaknesses are becoming practical or widespread would increase urgency; evidence that the threat remains remote would support a measured, risk-ranked rollout."
open_questions:
  - "Which systems in the organization have the longest cryptographic replacement lead times, and what production tests would reveal whether they can migrate safely?"
evidence:
  - id: "clm-8f4c4870e2"
    role: "support"
    title: "Why Post-Quantum Cryptography Migration Should Accelerate"
    url: "https://unmitigatedrisk.com/2026/12/why-the-nsa-wants-you-to-hurry/"
    domain: "unmitigatedrisk.com"
    captured_at: "2026-12-03"
    why_it_matters: "It directly supports measuring compatibility and exercising migration mechanisms in production."
  - id: "clm-d4ac9b4da0"
    role: "support"
    title: "Interpreting the NSA’s Cryptography Upgrade Warning"
    url: "https://news.ycombinator.com/item?id=50730738"
    domain: "news.ycombinator.com"
    captured_at: "2026-12-03"
    why_it_matters: "It explains why a significant but not immediate threat can still justify early migration."
  - id: "clm-9b5ab57621"
    role: "support"
    title: "How Connected-Car Security Flaws Enabled Remote Vehicle Control"
    url: "https://shubs.io/unlocking-any-car-from-x-brand-in-most-of-the-world/"
    domain: "shubs.io"
    captured_at: "2026-11-09"
    why_it_matters: "It supports reviewing connected systems for chains of weaknesses rather than evaluating vulnerabilities only in isolation."
  - id: "clm-20efc20b81"
    role: "support"
    title: "AI Amplifies Engineering Culture; It Does Not Replace Accountability"
    url: "https://www.iankduncan.com/engineering/2026-11-19-smart-people-who-give-a-shit-use-tools"
    domain: "iankduncan.com"
    captured_at: "2026-11-26"
    why_it_matters: "It links security risk to inadequate verification and understanding of AI-generated code."
revisions:
  - version: 10
    date: "2026-12-29"
    change_type: "strengthened"
    summary: "The position is strengthened by evidence that long replacement timelines and missed migration deadlines make early, production-tested preparation more important."
  - version: 9
    date: "2026-12-25"
    change_type: "strengthened"
    summary: "The prior position is strengthened by evidence that long lead times and deadlines alone may not deliver migration, while connected flaws and unverified AI-generated code reinforce system-wide accountability."
  - version: 8
    date: "2026-12-23"
    change_type: "strengthened"
    summary: "The position is strengthened by evidence that deadlines alone may not complete migration and that security failures can compound across systems, while preserving the earlier focus on long-lead change and accountable verification."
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

A threat need not be immediate or widespread to warrant action: some systems may take 10–20 years to replace, and a clear deadline with ample lead time may still fail to produce a completed migration. Teams should start by measuring compatibility and building and testing migration mechanisms in production, rather than assuming they can retrofit later.

Preparation also means treating security as a system-wide engineering responsibility. Connected weaknesses can compound into serious impact, while AI-generated code can increase risk when merged without verification or understanding. AI may also help uncover cryptographic weaknesses, though that possibility is an author’s view rather than a demonstrated timeline; neither it nor new tooling removes the need for accountable engineering judgment.
