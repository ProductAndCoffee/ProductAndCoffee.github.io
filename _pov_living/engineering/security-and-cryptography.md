---
layout: pov_living
pov: true
title: "Begin cryptographic migration before threats are practical, and make readiness observable through production testing and accountable security engineering."
id: "engineering/security-and-cryptography"
topic: "engineering"
topic_label: "Engineering"
question: "How should engineering teams prepare for accelerating cybersecurity and post-quantum threats?"
status: "active"
confidence: "medium-high"
position: "Begin cryptographic migration before threats are practical, and make readiness observable through production testing and accountable security engineering."
implication: "Prioritize systems by how long they take to replace, and test migration mechanisms in production. Review security-critical code—including AI-generated changes—and assess how weaknesses across systems could combine into a larger failure."
updated_at: "2026-12-10"
evidence_refreshed_at: "2026-12-10"
has_recent_change: true
counterarguments:
  - "The threat may be significant without being immediate or widespread, so accelerating migration can compete with other work; moreover, deadlines and lead time alone do not guarantee completion."
conditions_that_change_answer:
  - label: "Replacement timeline"
    detail: "The longer a system takes to replace, the earlier migration should begin; shorter timelines reduce the case for immediate migration, but not for testing readiness."
  - label: "Threat evidence"
    detail: "Evidence that cryptographic weaknesses are becoming practical would strengthen the case for faster migration; a distant or uncertain threat supports preparation without implying an emergency."
  - label: "Security verification capacity"
    detail: "If teams cannot verify AI-generated or other security-critical changes, they should limit reliance on automation until review and testing are reliable."
open_questions:
  - "Which systems in a team's environment have replacement timelines long enough that delaying migration would leave them exposed when cryptographic threats become practical?"
evidence:
  - id: "clm-8f4c4870e2"
    role: "support"
    title: "Why Post-Quantum Cryptography Migration Should Accelerate"
    url: "https://unmitigatedrisk.com/2026/12/why-the-nsa-wants-you-to-hurry/"
    domain: "unmitigatedrisk.com"
    captured_at: "2026-12-03"
    why_it_matters: "It supports measuring compatibility and exercising migration mechanisms in production as concrete readiness tests."
  - id: "clm-d4ac9b4da0"
    role: "support"
    title: "Interpreting the NSA’s Cryptography Upgrade Warning"
    url: "https://news.ycombinator.com/item?id=50730738"
    domain: "news.ycombinator.com"
    captured_at: "2026-12-03"
    why_it_matters: "It supports early migration when procurement and deployment timelines are long, even if the threat is not immediate."
  - id: "clm-9b5ab57621"
    role: "support"
    title: "How Connected-Car Security Flaws Enabled Remote Vehicle Control"
    url: "https://shubs.io/unlocking-any-car-from-x-brand-in-most-of-the-world/"
    domain: "shubs.io"
    captured_at: "2026-11-09"
    why_it_matters: "It grounds the recommendation to consider chains of weaknesses rather than assessing vulnerabilities only in isolation."
  - id: "clm-20efc20b81"
    role: "support"
    title: "AI Amplifies Engineering Culture; It Does Not Replace Accountability"
    url: "https://www.iankduncan.com/engineering/2026-11-19-smart-people-who-give-a-shit-use-tools"
    domain: "iankduncan.com"
    captured_at: "2026-11-26"
    why_it_matters: "It links AI-related risk to unverified code and weak engineering practice, supporting accountable review."
revisions:
  - version: 2
    date: "2026-12-10"
    change_type: "strengthened"
    summary: "The position is strengthened by evidence that deadlines may not deliver migration and that security failures can compound across system weaknesses, reinforcing production testing and accountable review."
  - version: 1
    date: "2026-12-06"
    change_type: "initial"
    summary: "Initial position: the claims support early, testable migration and accountable security practice, while distinguishing long-term preparation from an immediate threat."
---

A threat need not be imminent to justify action: some systems may take 10–20 years to replace, while a clear deadline and long lead time have still failed to ensure migration is completed. Teams should therefore treat readiness as demonstrated capability—compatibility measured and migration mechanisms exercised in production—not as a plan or deadline alone.

Preparation must also address how security failures compound. Connected-system incidents can arise from chains of overlooked weaknesses, while AI-generated code becomes dangerous when merged without verification or understanding. The practical response is to strengthen testing and preserve human accountability, while treating AI’s potential to uncover cryptographic weaknesses as a reason for vigilance rather than an established forecast.
