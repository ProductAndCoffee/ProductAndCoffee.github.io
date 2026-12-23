---
layout: pov_living
pov: true
title: "Prepare early for long-lead cryptographic change, and treat security as an accountable, system-wide engineering discipline."
id: "engineering/security-and-cryptography"
topic: "engineering"
topic_label: "Engineering"
question: "How should engineering teams prepare for accelerating cybersecurity and post-quantum threats?"
status: "active"
confidence: "medium-high"
position: "Prepare early for long-lead cryptographic change, and treat security as an accountable, system-wide engineering discipline."
implication: "Inventory systems by replacement lead time and cryptographic exposure, then prioritize migration mechanisms and production compatibility tests for the hardest-to-change systems. Require engineers to verify security-critical changes and assess how weaknesses across connected systems can combine."
updated_at: "2026-12-23"
evidence_refreshed_at: "2026-12-23"
has_recent_change: true
counterarguments:
  - "A significant threat may still be neither immediate nor widespread, so urgency should guide early planning rather than be treated as proof that every system needs the same immediate migration."
conditions_that_change_answer:
  - label: "Replacement lead time"
    detail: "The longer a system takes to replace, the earlier migration planning should begin."
  - label: "Compatibility"
    detail: "If migration mechanisms fail production compatibility tests, teams should resolve those constraints before relying on the migration plan."
  - label: "Threat timing"
    detail: "Evidence that a cryptographic threat is practical sooner would increase urgency; a less immediate threat supports staged preparation, not inaction."
  - label: "Connected-system exposure"
    detail: "More pathways for weaknesses to combine strengthen the case for assessing security across system boundaries."
open_questions:
  - "Which systems combine the longest replacement timelines with the greatest cryptographic exposure?"
evidence:
  - id: "clm-339913e7de"
    role: "support"
    title: "Interpreting the NSA’s Cryptography Upgrade Warning"
    url: "https://news.ycombinator.com/item?id=50730738"
    domain: "news.ycombinator.com"
    captured_at: "2026-12-03"
    why_it_matters: "The possibility of 10–20-year replacement timelines supports beginning migration planning well before a threat becomes practical."
  - id: "clm-cb240033ff"
    role: "support"
    title: "Why Post-Quantum Cryptography Migration Should Accelerate"
    url: "https://unmitigatedrisk.com/2026/12/why-the-nsa-wants-you-to-hurry/"
    domain: "unmitigatedrisk.com"
    captured_at: "2026-12-03"
    why_it_matters: "The DNSSEC example warns that deadlines and ample lead time do not guarantee completed migration."
  - id: "clm-9b5ab57621"
    role: "support"
    title: "How Connected-Car Security Flaws Enabled Remote Vehicle Control"
    url: "https://shubs.io/unlocking-any-car-from-x-brand-in-most-of-the-world/"
    domain: "shubs.io"
    captured_at: "2026-11-09"
    why_it_matters: "It shows why teams should assess how weaknesses across connected systems can combine."
  - id: "clm-20efc20b81"
    role: "support"
    title: "AI Amplifies Engineering Culture; It Does Not Replace Accountability"
    url: "https://www.iankduncan.com/engineering/2026-11-19-smart-people-who-give-a-shit-use-tools"
    domain: "iankduncan.com"
    captured_at: "2026-11-26"
    why_it_matters: "It supports requiring human verification and understanding of AI-generated security-critical code."
revisions:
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

Cryptographic threats need not be immediate to justify action: some systems may take 10–20 years to replace, and the DNSSEC example shows that even a clear deadline and long lead time may not ensure migration is completed. Teams should begin with long-lead systems, build migration mechanisms, and test compatibility in production rather than assume a plan or deadline is enough.

Preparation must also account for how ordinary weaknesses can compound across connected systems. AI may help surface unforeseen cryptographic weaknesses, while AI-generated code can introduce risk if merged without verification; neither possibility removes engineers’ responsibility to understand and assess security-critical changes.
