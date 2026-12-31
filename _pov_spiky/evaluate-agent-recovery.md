---
layout: pov_spiky
pov: true
title: "Crash recovery is not reliability unless evals prove the agent resumes without duplicating or corrupting work."
id: "evaluate-agent-recovery"
status: "active"
topics:
  - "ai"
  - "engineering"
claim: "Crash recovery is not reliability unless evals prove the agent resumes without duplicating or corrupting work."
implication: "Add fault-injection cases to agent evaluations: interrupt runs before and after tool calls, then score whether recovery preserves task state and avoids repeated side effects. Compare results with uninterrupted runs."
updated_at: "2026-12-06"
evidence_refreshed_at: "2026-12-06"
topic_contributions:
  - topic: "engineering"
    contribution: "Pi Durable checkpoints agent work and is designed to recover from crashes and continue across handoffs."
  - topic: "ai"
    contribution: "Agent evaluation guidance tests multi-turn model-and-harness behavior using isolated trials, robust graders, and monitoring."
why_they_connect: "Persistence carries agent state across failures, while evaluation provides a way to test whether that recovered state still produces correct outcomes."
where_it_breaks:
  - "Fault-injection tests show no meaningful difference in correctness or side effects between resumed and uninterrupted runs."
  - "The agent performs only read-only or naturally idempotent actions, so repeated work cannot cause material harm."
evidence:
  - id: "clm-653a4f03ad"
    topic: "engineering"
    role: "contribution"
    title: "Pi Durable: A Durable, Extensible Harness for Long-Running Agents"
    url: "https://earendil.com/posts/pi-durable/"
    domain: "earendil.com"
    captured_at: "2026-10-02"
    why_it_matters: "It describes checkpointed tasks and crash recovery, the engineering behavior whose reliability needs to be tested."
  - id: "clm-184bcafb18"
    topic: "ai"
    role: "contribution"
    title: "A Practical Guide to Evaluating AI Agents"
    url: "https://www.anthropic.com/research/demystifying-evals-for-ai-agents"
    domain: "anthropic.com"
    captured_at: "2026-11-17"
    why_it_matters: "It provides evaluation methods for multi-turn agent behavior, including isolated trials, transcript review, and production monitoring."
revisions:
  - version: 1
    date: "2026-12-06"
    change_type: "initial"
    summary: "Initial cross-topic synthesis connecting ai, engineering."
---

Durable agent frameworks checkpoint model requests, tool calls, and other work so applications can recover from crashes and continue across conversations or handoffs. That extends an agent’s useful life, but also creates a new question: after interruption, does it know what has already happened? A resumed run that repeats a payment, overwrites a file, or skips a completed step can be worse than one that simply fails visibly.

Agent evaluations already treat success as a multi-turn interaction between a model and its harness, and recommend isolated trials, transcript review, and ongoing monitoring. Applying that discipline to recovery makes durability a testable behavior rather than a reassuring architectural feature. The relevant unit is not just task completion, but completion across interruptions without harmful duplicate actions or lost state.
