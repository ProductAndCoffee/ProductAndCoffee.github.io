---
layout: pov_spiky
pov: true
title: "Crash recovery isn't reliability until repeated evals show resumed agents preserve state and don't replay unsafe side effects."
id: "evaluate-agent-recovery"
status: "active"
topics:
  - "ai"
  - "engineering"
claim: "Crash recovery isn't reliability until repeated evals show resumed agents preserve state and don't replay unsafe side effects."
implication: "Inject interruptions before and after tool calls, then run repeated trials that score task correctness, state preservation, and duplicate side effects against uninterrupted runs. Track whether each tool is safe to replay, and use consistency across trials—not just occasional success—as the recovery bar."
updated_at: "2026-12-31"
evidence_refreshed_at: "2026-12-31"
topic_contributions:
  - topic: "engineering"
    contribution: "Durable checkpoints enable restart, but tool-specific replay safety determines whether resuming can duplicate actions."
  - topic: "ai"
    contribution: "Product-specific evals and repeated-trial consistency measure whether recovery reliably achieves intended outcomes."
why_they_connect: "Both topics show that restoring stored state is only useful when the system can repeat the full task without turning recovery into a new source of failure."
where_it_breaks:
  - "Fault-injection trials show no meaningful difference in correctness or side effects between resumed and uninterrupted runs."
  - "The agent performs only read-only or naturally idempotent actions, so replay cannot cause material harm."
evidence:
  - id: "clm-a90e58b491"
    topic: "engineering"
    role: "contribution"
    title: "Pi Durable: A Durable, Extensible Harness for Long-Running Agents"
    url: "https://earendil.com/posts/pi-durable/"
    domain: "earendil.com"
    captured_at: "2026-10-02"
    why_it_matters: "It directly links restart behavior to persisted checkpoints and whether a tool is safe to rerun."
  - id: "clm-580d4d821b"
    topic: "ai"
    role: "contribution"
    title: "A Practical Guide to Evaluating AI Agents"
    url: "https://www.anthropic.com/research/demystifying-evals-for-ai-agents"
    domain: "anthropic.com"
    captured_at: "2026-11-17"
    why_it_matters: "It distinguishes one-time success from consistency across repeated trials, supporting a stronger recovery reliability test."
  - id: "clm-195aa76871"
    topic: "ai"
    role: "contribution"
    title: "AI Evals: Benchmarks vs. Product-Specific Tests"
    url: "https://hamel.dev/blog/posts/evals-faq/what-are-llm-evals.html"
    domain: "hamel.dev"
    captured_at: "2026-11-17"
    why_it_matters: "It grounds recovery tests in user-relevant outcomes such as selecting the correct item and confirming tool actions succeeded."
revisions:
  - version: 2
    date: "2026-12-31"
    change_type: "strengthened"
    summary: "Durable-harness evidence clarifies that replay safety is tool-specific, while evaluation evidence supports testing recovery consistency across repeated trials."
  - version: 1
    date: "2026-12-06"
    change_type: "initial"
    summary: "Initial cross-topic synthesis connecting ai, engineering."
---

Persisting checkpoints makes unfinished work resumable, but replay behavior depends on whether a tool is safe to run again. That leaves a gap between surviving a crash and reliably completing the task: a resumed agent may repeat an external action or continue from corrupted state even when its process and transcript return intact.

Recovery therefore needs product-level evals that interrupt runs around tool calls and measure both outcomes and side effects across repeated trials. A single successful recovery can hide inconsistent behavior; repeated-trial consistency makes reliability visible, while tool-specific replay rules identify where recovery needs protection.
