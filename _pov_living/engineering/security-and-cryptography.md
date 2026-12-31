---
layout: pov_living
pov: true
title: "Begin cryptographic migration before threats are practical, test compatibility and rollout in production, and keep security-critical work accountable to humans."
id: "engineering/security-and-cryptography"
topic: "engineering"
topic_label: "Engineering"
question: "How should engineering teams prepare for accelerating cybersecurity and post-quantum threats?"
status: "active"
confidence: "medium-high"
position: "Begin cryptographic migration before threats are practical, test compatibility and rollout in production, and keep security-critical work accountable to humans."
implication: "Inventory cryptographic dependencies and replacement timelines, prioritizing systems that are hardest to change. Exercise migration mechanisms in production and review changes for weaknesses that could combine across connected systems."
updated_at: "2026-12-31"
evidence_refreshed_at: "2026-12-31"
has_recent_change: true
counterarguments:
  - "A significant threat may still be neither immediate nor widespread, so an indiscriminate emergency migration could be less appropriate than prioritizing long-lead systems and testing compatibility."
conditions_that_change_answer:
  - label: "Replacement lead time"
    detail: "Systems with very long procurement or deployment timelines strengthen the case for starting migration earlier; shorter timelines may allow more targeted sequencing."
  - label: "Threat immediacy"
    detail: "Evidence that a threat is practical or widespread would justify faster, broader action; a distant or limited threat supports prioritization rather than panic."
  - label: "Compatibility and rollout results"
    detail: "Production testing that reveals incompatibilities or unreliable migration mechanisms would make resolving those issues a more urgent prerequisite."
  - label: "AI capability"
    detail: "Stronger evidence that AI can uncover cryptographic weaknesses would increase the urgency of migration and verification; this claim is currently presented as an author’s belief."
open_questions:
  - "Which cryptographic dependencies in a given organization have the longest replacement timelines and the least-tested migration paths?"
evidence:
  - id: "clm-339913e7de"
    role: "support"
    title: "Interpreting the NSA’s Cryptography Upgrade Warning"
    url: "https://news.ycombinator.com/item?id=50730738"
    domain: "news.ycombinator.com"
    captured_at: "2026-12-03"
    why_it_matters: "The possible 10–20-year replacement horizon supports beginning migration well before a threat becomes practical."
  - id: "clm-cb240033ff"
    role: "support"
    title: "Why Post-Quantum Cryptography Migration Should Accelerate"
    url: "https://unmitigatedrisk.com/2026/12/why-the-nsa-wants-you-to-hurry/"
    domain: "unmitigatedrisk.com"
    captured_at: "2026-12-03"
    why_it_matters: "The DNSSEC example shows that deadlines and lead time alone may not complete migration work."
  - id: "clm-9b5ab57621"
    role: "support"
    title: "How Connected-Car Security Flaws Enabled Remote Vehicle Control"
    url: "https://shubs.io/unlocking-any-car-from-x-brand-in-most-of-the-world/"
    domain: "shubs.io"
    captured_at: "2026-11-09"
    why_it_matters: "It shows why security review must consider how multiple weaknesses can combine across connected systems."
  - id: "clm-20efc20b81"
    role: "support"
    title: "AI Amplifies Engineering Culture; It Does Not Replace Accountability"
    url: "https://www.iankduncan.com/engineering/2026-11-19-smart-people-who-give-a-shit-use-tools"
    domain: "iankduncan.com"
    captured_at: "2026-11-26"
    why_it_matters: "It supports verification and accountability rather than merging security-sensitive generated code without understanding."
revisions:
  - version: 12
    date: "2026-12-31"
    change_type: "strengthened"
    summary: "The earlier position is reinforced by evidence on long replacement timelines, incomplete migrations despite deadlines, production testing, and risks from combined weaknesses."
  - version: 11
    date: "2026-12-31"
    change_type: "strengthened"
    summary: "The position is strengthened by evidence that long replacement cycles and deadlines that fail to ensure completion make early, production-tested migration prudent, alongside accountable security review."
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

Post-quantum migration is a long-lead engineering program, not a response to wait until a threat is immediate: some systems may take 10–20 years to replace, and even a clear deadline may not ensure migration is completed. Teams should measure compatibility and test rollout mechanisms in production rather than assuming a plan will work when needed.

Threats also extend beyond a single cryptographic break. AI may uncover unanticipated weaknesses, while connected systems can turn individually overlooked flaws into a much larger compromise. These risks support rigorous verification and human accountability for security-critical changes, without treating every threat as immediate or widespread.
