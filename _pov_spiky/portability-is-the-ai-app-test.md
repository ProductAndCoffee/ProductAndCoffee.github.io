---
layout: pov_spiky
pov: true
title: "For AI-built apps, generation is table stakes; real malleability is portable code, shared data, and workflows that survive outside the builder."
id: "portability-is-the-ai-app-test"
status: "active"
topics:
  - "ai"
  - "engineering"
  - "product"
claim: "For AI-built apps, generation is table stakes; real malleability is portable code, shared data, and workflows that survive outside the builder."
implication: "Build and publish a small app in ChatGPT Sites, then test whether its code, data, and workflows can be reused elsewhere—not merely hosted elsewhere. Track time, data loss, and undocumented or blocked interfaces as product defects."
updated_at: "2026-12-31"
evidence_refreshed_at: "2026-12-31"
topic_contributions:
  - topic: "ai"
    contribution: "The Linux-phone discussion shows that easier AI-assisted app creation cannot overcome missing access to essential services and APIs."
why_they_connect: "Across these domains, the constraint shifts from creating software to whether users can connect it to the data, services, and workflows they need."
where_it_breaks:
  - "A reliable, documented export and publishing interface makes code, data, and workflows easy to reuse across hosts."
  - "Users can adapt and compose their Sites with other tools and shared data without needing to move them elsewhere."
  - "Most users consistently prefer a hosted, closed workflow even when practical reuse and exit paths are available."
evidence:
  - id: "clm-9ec3267605"
    topic: "engineering"
    role: "contribution"
    title: "Malleable Software: Giving Users Agency to Shape Their Tools"
    url: "https://www.inkandswitch.com/essay/malleable-software/"
    domain: "inkandswitch.com"
    captured_at: "2026-09-28"
    why_it_matters: "It directly distinguishes user agency through adaptable tools and shared workflows from code generation alone."
  - id: "clm-b3ad258c6f"
    topic: "product"
    role: "contribution"
    title: "ChatGPT Sites: Capabilities, Updates, and Remaining Limits"
    url: "https://stacktr.ee/blog/what-is-chatgpt-sites"
    domain: "stacktr.ee"
    captured_at: "2026-09-25"
    why_it_matters: "It identifies missing public publishing interfaces and undocumented export behavior that make Sites a practical portability test."
  - id: "clm-5dfb4bf0a1"
    topic: "ai"
    role: "contribution"
    title: "AI, Regulation, and the Future of Linux Phones"
    url: "https://news.ycombinator.com/item?id=50776982"
    domain: "news.ycombinator.com"
    captured_at: "2026-12-06"
    why_it_matters: "It shows that easier AI-assisted app creation still leaves access to essential services and customer-facing APIs as obstacles."
revisions:
  - version: 3
    date: "2026-12-31"
    change_type: "strengthened"
    summary: "The existing portability test is reinforced by evidence that malleability depends on connecting tools and shared data, while Sites' undocumented export and interface limits make that test concrete."
  - version: 2
    date: "2026-12-31"
    change_type: "narrowed"
    summary: "The portability thesis still holds, but the evidence sharpens portability from host migration alone to reuse of code, data, and workflows."
  - version: 1
    date: "2026-12-06"
    change_type: "initial"
    summary: "Initial cross-topic synthesis connecting engineering, product."
---

AI can make creating or adapting software easier, but code generation alone does not give users agency: tools become malleable when people can adapt them and connect them to shared data and workflows. That makes portability a test of whether users can shape what they build, not just move where it runs.

ChatGPT Sites makes this test concrete: its documented limits include no public API or MCP publishing interface, while export behavior is undocumented. The broader lesson also appears in the Linux-phone debate: easier app creation does not solve access to essential services, making open standards and customer-facing APIs consequential. The claim is strengthened, but portability should mean practical reuse and connection—not simply an escape hatch from hosting.
