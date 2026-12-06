---
layout: pov_spiky
pov: true
title: "Teach AI oversight by letting users catch one convincing mistake."
id: "teach-ai-oversight"
status: "active"
topics:
  - ai
  - aviation
  - product
claim: "Teach AI oversight by letting users catch one convincing mistake."
implication: "Compare whether users catch a later AI error after completing a 2-minute mistake-spotting onboarding exercise versus a standard feature walkthrough in high-stakes workflows."
updated_at: "2026-12-06"
topic_contributions:
  - topic: "aviation"
    contribution: "Rehearsing rare failures in simulators builds far better operator calibration than passive safety briefings."
  - topic: "ai"
    contribution: "Users readily accept plausible LLM suggestions without prior exposure to subtle failure modes."
  - topic: "product"
    contribution: "Onboarding friction narrows this intervention to high-stakes workflows where errors are costly."
why_they_connect: "Both domains face low-frequency, high-plausibility automation failures where passive documentation fails to build vigilance."
where_it_breaks:
  - "In low-stakes creative tools, deliberate error drills add friction without meaningful safety upside."
  - "If the staged mistake feels contrived or erodes trust too aggressively, users may abandon the assistant instead of calibrating judgment."
evidence:
  - id: "ev-10"
    topic: "aviation"
    title: "Automation Surprise and Simulator-Based Recovery Training"
    url: "https://ntrs.nasa.gov/"
    domain: "ntrs.nasa.gov"
    captured_at: "2026-11-14"
    why_it_matters: "Demonstrates that pilots only internalize mode-confusion risks when forced to diagnose a live, plausible instrument discrepancy."
  - id: "ev-11"
    topic: "ai"
    title: "Fluent Hallucinations and Over-Reliance in Knowledge Work"
    url: "https://arxiv.org/"
    domain: "arxiv.org"
    captured_at: "2026-11-28"
    why_it_matters: "Shows that static confidence warnings fail to reduce acceptance of fabricated citations, whereas interactive verification cues measurably improve scrutiny."
  - id: "ev-12"
    topic: "product"
    title: "Designing Productive Friction in Enterprise Onboarding"
    url: "https://www.nngroup.com/"
    domain: "nngroup.com"
    captured_at: "2026-12-02"
    why_it_matters: "Establishes that brief, purposeful checkpoints during setup increase long-term trust and reduce costly downstream errors in regulated workflows."
revisions:
  - version: 1
    date: "2026-12-06"
    change_type: "initial"
    summary: "Initial cross-topic synthesis connecting aviation failure rehearsal, AI automation bias, and product onboarding friction."
---

Passive safety disclaimers fail because they treat vigilance as a reading comprehension problem rather than a perceptual skill. Telling a user that an AI assistant "may occasionally hallucinate" does nothing to disrupt automation bias when the model's output arrives wrapped in fluent, confident prose. By the time a subtle factual or logical error appears in production, the user has already been conditioned by dozens of effortless, accurate completions to skim rather than verify.

Calibrated skepticism requires visceral, hands-on exposure to how a system fails before the stakes are real. When onboarding deliberately stages one plausible, high-signal mistake—and lets the user experience the satisfaction of catching it—it establishes a concrete mental model of the boundary between model fluency and actual reliability.
