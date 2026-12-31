---
layout: pov_spiky
pov: true
title: "AI agents should be judged by whether they close human workflow loops, not by how many tasks they execute."
id: "measure-closed-workflow-loops"
status: "active"
topics:
  - "engineering"
  - "product"
claim: "AI agents should be judged by whether they close human workflow loops, not by how many tasks they execute."
implication: "Pilot an agent in a workflow with explicit handoffs and compare it with the existing process on completed outcomes, unresolved handoffs, and human rework—not just agent task counts."
updated_at: "2026-12-08"
evidence_refreshed_at: "2026-12-08"
topic_contributions:
  - topic: "product"
    contribution: "Care-coordination outcomes depended on workflow design, governance, and defined ownership, not software alone."
why_they_connect: "In both settings, automation produces value only when someone owns the handoff from a system’s action to a verified real-world outcome."
where_it_breaks:
  - "In workflows with no meaningful human handoffs or downstream consequences, task completion may be an adequate measure."
  - "If a controlled pilot shows that agent task counts reliably predict completed outcomes and rework, the distinction may not justify a separate metric."
evidence:
  - id: "clm-f5b6488635"
    topic: "engineering"
    role: "contribution"
    title: "AI Amplifies Engineering Culture; It Does Not Replace Accountability"
    url: "https://www.iankduncan.com/engineering/2026-11-19-smart-people-who-give-a-shit-use-tools"
    domain: "iankduncan.com"
    captured_at: "2026-11-26"
    why_it_matters: "It links AI’s effects to verification, ownership, and accountability rather than to code generation alone."
  - id: "clm-ffc95c7971"
    topic: "product"
    role: "contribution"
    title: "Epic Compass Rose: Care Coordination, Implementation, and Value-Based Outcomes"
    url: "https://www.mindbowser.com/epic-compass-rose-guide-to-care-coordination/"
    domain: "mindbowser.com"
    captured_at: "2026-10-21"
    why_it_matters: "It shows that care-coordination results depended on workflow redesign and explicit task ownership, with mixed operational measures."
revisions:
  - version: 1
    date: "2026-12-08"
    change_type: "initial"
    summary: "Initial cross-topic synthesis connecting engineering, product."
---

Agentic coding can remove routine work, but faster execution does not establish that anyone owns the result. The engineering account argues that AI amplifies existing habits: verification and accountability produce deeper work, while carelessness ships unverified code faster.

Care coordination offers a concrete parallel: software alone did not determine outcomes; workflow redesign, standardized data, training, governance, and named task ownership mattered, and some measured results were mixed. The useful unit of automation is therefore the completed loop between people and systems, not the task an agent claims to have finished.
