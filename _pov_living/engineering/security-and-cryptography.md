---
layout: pov_living
pov: true
title: "Start cryptographic migration early and make security an accountable, system-wide engineering practice."
id: "engineering/security-and-cryptography"
topic: "engineering"
topic_label: "Engineering"
question: "How should engineering teams prepare for accelerating cybersecurity and post-quantum threats?"
status: "active"
confidence: "medium-high"
position: "Start cryptographic migration early and make security an accountable, system-wide engineering practice."
implication: "Inventory cryptographic exposure and replacement lead times, then prioritize migration mechanisms and production compatibility tests for systems hardest to change. Require verification of security-critical changes and review how weaknesses across connected systems can combine."
updated_at: "2026-12-25"
evidence_refreshed_at: "2026-12-25"
has_recent_change: true
counterarguments:
  - "A significant threat is not necessarily immediate or widespread, and the possibility that AI may uncover unanticipated cryptographic weaknesses is an author’s concern rather than established evidence of a present break."
conditions_that_change_answer:
  - label: "Replacement lead time"
    detail: "Long procurement or deployment timelines strengthen the case for starting migration early; shorter timelines reduce the need to begin as far in advance."
  - label: "Threat immediacy"
    detail: "Evidence that a cryptographic threat is practical or widespread would make migration more urgent; a distant, limited threat supports planned prioritization rather than panic."
  - label: "Production compatibility"
    detail: "If migration mechanisms fail compatibility tests, teams should prioritize resolving those failures before relying on the migration in production."
open_questions:
  - "Which systems in the organization combine cryptographic exposure with replacement timelines long enough to require migration work now?"
evidence:
  - id: "clm-339913e7de"
    role: "support"
    title: "Interpreting the NSA’s Cryptography Upgrade Warning"
    url: "https://news.ycombinator.com/item?id=50730738"
    domain: "news.ycombinator.com"
    captured_at: "2026-12-03"
    why_it_matters: "The cited 10–20-year replacement timelines show why preparation may need to precede practical threats by years."
  - id: "clm-8f4c4870e2"
    role: "support"
    title: "Why Post-Quantum Cryptography Migration Should Accelerate"
    url: "https://unmitigatedrisk.com/2026/12/why-the-nsa-wants-you-to-hurry/"
    domain: "unmitigatedrisk.com"
    captured_at: "2026-12-03"
    why_it_matters: "It supports building migration mechanisms and testing compatibility in production."
  - id: "clm-9b5ab57621"
    role: "support"
    title: "How Connected-Car Security Flaws Enabled Remote Vehicle Control"
    url: "https://shubs.io/unlocking-any-car-from-x-brand-in-most-of-the-world/"
    domain: "shubs.io"
    captured_at: "2026-11-09"
    why_it_matters: "It demonstrates how individually overlooked weaknesses can compound across connected systems."
  - id: "clm-20efc20b81"
    role: "support"
    title: "AI Amplifies Engineering Culture; It Does Not Replace Accountability"
    url: "https://www.iankduncan.com/engineering/2026-11-19-smart-people-who-give-a-shit-use-tools"
    domain: "iankduncan.com"
    captured_at: "2026-11-26"
    why_it_matters: "It ties AI-related risk to verification and engineering accountability rather than treating it as inevitable."
revisions:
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

Post-quantum risk need not be immediate to justify action: some systems may take 10–20 years to replace, and even clear deadlines with extensive lead time may not ensure migration is completed. Teams should therefore identify long-lead systems early, build migration mechanisms, and test compatibility in production rather than wait for a threat to become practical.

Preparation also means treating security as a system property and an accountable engineering responsibility. Connected-car weaknesses show how overlooked flaws can combine into much greater impact, while AI-generated code is dangerous when merged without verification or understanding. Possible AI-assisted discovery of cryptographic weaknesses adds uncertainty, not a reason to abandon disciplined review.
