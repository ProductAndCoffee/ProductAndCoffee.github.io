---
layout: pov_living
pov: true
title: "For reliable deployment, prioritize fit-for-purpose harnesses and living evaluations; stronger models help, but do not replace them."
id: "ai/harnesses-and-evaluation"
topic: "ai"
topic_label: "AI"
question: "What matters more for reliable AI systems: stronger models or better harnesses and evaluations?"
status: "active"
confidence: "medium"
position: "For reliable deployment, prioritize fit-for-purpose harnesses and living evaluations; stronger models help, but do not replace them."
implication: "Test model-and-harness combinations against outcome-based evaluations before launch, then monitor them in production and re-evaluate after changes. Match the harness’s guidance and autonomy to the model’s capability."
updated_at: "2026-12-06"
evidence_refreshed_at: "2026-12-06"
has_recent_change: true
counterarguments:
  - "Harness improvements do not help every model equally: the evidence says weaker models may benefit from presets while stronger models can benefit from greater autonomy, so model capability can change which harness works best."
conditions_that_change_answer:
  - label: "Model capability"
    detail: "If the model is weak, more structured harness support may matter more; if it is strong, excessive harness decisions may limit its performance."
  - label: "Deployment changes"
    detail: "If the model or operating environment changes often, continuous production monitoring and re-evaluation become more important than one-time pre-deployment testing."
  - label: "Evaluation quality"
    detail: "If evaluations lack reliable data or suitable success criteria, their results may not support confident deployment decisions."
open_questions:
  - "Across representative real-world tasks, how much do stronger models improve reliability compared with well-matched harnesses and continuously maintained evaluations?"
evidence:
  - id: "clm-d1a0af9a65"
    role: "support"
    title: "AI Evaluations for Reliable Deployment"
    url: "https://www.thoughtworks.com/en-in/insights/decoder/a/ai-evals"
    domain: "thoughtworks.com"
    captured_at: "2026-11-17"
    why_it_matters: "It describes how evaluations identify risks before launch and monitor system performance after deployment."
  - id: "clm-d2a35211a1"
    role: "support"
    title: "A Practical Guide to Evaluating AI Agents"
    url: "https://www.anthropic.com/research/demystifying-evals-for-ai-agents"
    domain: "anthropic.com"
    captured_at: "2026-11-17"
    why_it_matters: "It supports evaluating whether agents achieve valid outcomes rather than enforcing fixed action sequences."
  - id: "clm-70fd3d63e8"
    role: "boundary"
    title: "Freehand: A Minimal Harness for Stronger AI Agents"
    url: "https://microsoft.github.io/FreeHand/"
    domain: "microsoft.github.io"
    captured_at: "2026-12-05"
    why_it_matters: "It shows that the best harness design depends on model capability."
revisions:
  - version: 1
    date: "2026-12-06"
    change_type: "initial"
    summary: "Initial synthesis from 3 AI sources."
---

Reliability is a property of the deployed system, not just the model. Evaluations can expose errors and risks before launch, while ongoing monitoring is needed because models and their environments change. Agent evaluations are most useful when they verify outcomes rather than demand one prescribed sequence of actions.

Harnesses also affect performance, though their value depends on model capability: presets can help weaker models, while stronger ones may benefit from more autonomy. The evidence therefore favors improving the surrounding system and measuring it continuously, rather than treating model strength as a sufficient proxy for reliability.
