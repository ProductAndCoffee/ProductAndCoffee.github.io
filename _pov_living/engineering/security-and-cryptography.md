---
layout: pov_living
pov: true
title: "Start cryptographic migration early, test compatibility and rollout mechanisms in production, and keep security-critical changes accountable to human review."
id: "engineering/security-and-cryptography"
topic: "engineering"
topic_label: "Engineering"
question: "How should engineering teams prepare for accelerating cybersecurity and post-quantum threats?"
status: "active"
confidence: "medium-high"
position: "Start cryptographic migration early, test compatibility and rollout mechanisms in production, and keep security-critical changes accountable to human review."
implication: "Inventory cryptographic dependencies and replacement lead times, prioritizing systems that are difficult to change. Exercise migration mechanisms in production and review security-critical changes for how weaknesses could combine across connected systems."
updated_at: "2026-12-31"
evidence_refreshed_at: "2026-12-31"
has_recent_change: true
counterarguments:
  - "A cryptographic threat can be significant without being immediate or widespread, so treating every system as an urgent replacement could overstate present risk; migration priority should reflect exposure and replacement timelines."
conditions_that_change_answer:
  - label: "Replacement lead time"
    detail: "Systems with long procurement or deployment cycles strengthen the case for starting migration well before a threat becomes practical."
  - label: "Threat immediacy and reach"
    detail: "Evidence that a threat is immediate or widespread would justify more urgent migration; limited or distant risk supports staged prioritization."
  - label: "Compatibility and rollout readiness"
    detail: "Poor compatibility or untested migration mechanisms increase the need for early production exercises; demonstrated readiness may reduce the urgency of preparatory work."
  - label: "Connected-system exposure"
    detail: "Evidence of weaknesses that can compound across connected systems would raise the priority of security review beyond cryptography alone."
open_questions:
  - "Which deployed systems have cryptographic dependencies and replacement timelines long enough that migration must begin now?"
evidence:
  - id: "clm-339913e7de"
    role: "support"
    title: "Interpreting the NSA’s Cryptography Upgrade Warning"
    url: "https://news.ycombinator.com/item?id=50730738"
    domain: "news.ycombinator.com"
    captured_at: "2026-12-03"
    why_it_matters: "The stated 10–20-year replacement horizon supports treating migration as long-lead work."
  - id: "clm-cb240033ff"
    role: "support"
    title: "Why Post-Quantum Cryptography Migration Should Accelerate"
    url: "https://unmitigatedrisk.com/2026/12/why-the-nsa-wants-you-to-hurry/"
    domain: "unmitigatedrisk.com"
    captured_at: "2026-12-03"
    why_it_matters: "The DNSSEC example shows that deadlines and lead time alone may not complete migration."
  - id: "clm-9b5ab57621"
    role: "support"
    title: "How Connected-Car Security Flaws Enabled Remote Vehicle Control"
    url: "https://shubs.io/unlocking-any-car-from-x-brand-in-most-of-the-world/"
    domain: "shubs.io"
    captured_at: "2026-11-09"
    why_it_matters: "It grounds the recommendation to assess how individually overlooked weaknesses can compound across connected systems."
  - id: "clm-20efc20b81"
    role: "support"
    title: "AI Amplifies Engineering Culture; It Does Not Replace Accountability"
    url: "https://www.iankduncan.com/engineering/2026-11-19-smart-people-who-give-a-shit-use-tools"
    domain: "iankduncan.com"
    captured_at: "2026-11-26"
    why_it_matters: "It links security risk from AI-generated code to inadequate verification and engineering accountability."
revisions:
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

Cryptographic migration is long-lead engineering, not a task to defer until a threat is immediate: some systems may take 10–20 years to replace, and even a clear deadline with extensive lead time has not guaranteed completion. Teams should measure compatibility and exercise migration mechanisms in production rather than assume that plans or deadlines will produce a safe transition.

Preparation also means treating security as a system property and preserving engineering accountability. Individually overlooked weaknesses can combine into severe outcomes, while unverified AI-generated code can introduce danger through failures of review and understanding. The case for early preparation is therefore strong, but it supports prioritized, verified migration—not indiscriminate emergency replacement.
