---
layout: pov_living
pov: true
title: "Start cryptographic migration early, but make readiness measurable: test compatibility, rehearse changes, and preserve human accountability."
id: "engineering/security-and-cryptography"
topic: "engineering"
topic_label: "Engineering"
question: "How should engineering teams prepare for accelerating cybersecurity and post-quantum threats?"
status: "active"
confidence: "medium-high"
position: "Start cryptographic migration early, but make readiness measurable: test compatibility, rehearse changes, and preserve human accountability."
implication: "Inventory systems and dependencies now, then prioritize migration by replacement timeline and verify migration mechanisms in production. Review AI-generated code and security-critical changes rather than treating automation as a substitute for engineering judgment."
updated_at: "2026-12-06"
evidence_refreshed_at: "2026-12-06"
has_recent_change: true
counterarguments:
  - "The cryptographic threat may be significant without being immediate or widespread, so the evidence supports early, staged preparation—not assuming an urgent, uniform migration deadline."
conditions_that_change_answer:
  - label: "Replacement timeline"
    detail: "Systems with long procurement or deployment timelines strengthen the case for starting migration earlier."
  - label: "Compatibility readiness"
    detail: "Poorly measured compatibility or untested migration mechanisms increase the need for discovery and production exercises before a deadline."
  - label: "AI code practices"
    detail: "If AI-generated code is merged without verification or understanding, stronger human review and accountability become more urgent."
open_questions:
  - "Which systems in a typical engineering estate have the longest replacement timelines and the greatest compatibility barriers to post-quantum migration?"
evidence:
  - id: "clm-d4ac9b4da0"
    role: "support"
    title: "Interpreting the NSA’s Cryptography Upgrade Warning"
    url: "https://news.ycombinator.com/item?id=50730738"
    domain: "news.ycombinator.com"
    captured_at: "2026-12-03"
    why_it_matters: "It explains why long procurement and deployment timelines make early migration prudent even when threats are not immediate."
  - id: "clm-8f4c4870e2"
    role: "support"
    title: "Why Post-Quantum Cryptography Migration Should Accelerate"
    url: "https://unmitigatedrisk.com/2026/12/why-the-nsa-wants-you-to-hurry/"
    domain: "unmitigatedrisk.com"
    captured_at: "2026-12-03"
    why_it_matters: "It grounds the practical recommendation to measure compatibility and exercise migration mechanisms in production."
  - id: "clm-9b5ab57621"
    role: "support"
    title: "How Connected-Car Security Flaws Enabled Remote Vehicle Control"
    url: "https://shubs.io/unlocking-any-car-from-x-brand-in-most-of-the-world/"
    domain: "shubs.io"
    captured_at: "2026-11-09"
    why_it_matters: "It shows why teams should consider interacting weaknesses across security layers, not only isolated vulnerabilities."
  - id: "clm-20efc20b81"
    role: "support"
    title: "AI Amplifies Engineering Culture; It Does Not Replace Accountability"
    url: "https://www.iankduncan.com/engineering/2026-11-19-smart-people-who-give-a-shit-use-tools"
    domain: "iankduncan.com"
    captured_at: "2026-11-26"
    why_it_matters: "It links AI-related code risk to verification and engineering accountability rather than to AI use alone."
revisions:
  - version: 1
    date: "2026-12-06"
    change_type: "initial"
    summary: "Initial position: the claims support early, testable migration and accountable security practice, while distinguishing long-term preparation from an immediate threat."
---

A threat need not be immediate to warrant action: some systems take 10–20 years to replace, so waiting for a practical cryptographic threat may leave too little time. Teams should measure compatibility and build and exercise migration mechanisms; a clear deadline and long lead time have not always been enough to complete migration.

Preparation should also address how weaknesses combine across infrastructure, credentials, identity, and MFA, rather than treating each flaw in isolation. AI can increase the risks of weak practice when generated code is merged without verification or understanding, so accountability and repeated security testing remain essential.
