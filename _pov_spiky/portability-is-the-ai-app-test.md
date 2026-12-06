---
layout: pov_spiky
pov: true
title: "For AI-built apps, portability—not generation speed—will determine whether “anyone can make software” becomes real."
id: "portability-is-the-ai-app-test"
status: "active"
topics:
  - "engineering"
  - "product"
claim: "For AI-built apps, portability—not generation speed—will determine whether “anyone can make software” becomes real."
implication: "Run a migration test: build and publish a small app in ChatGPT Sites, then measure the time and data loss involved in moving its code and data to another host. Treat undocumented or blocked exits as a product defect, not a minor limitation."
updated_at: "2026-12-06"
topic_contributions:
  - topic: "product"
    contribution: "ChatGPT Sites reduces the friction of creating and publishing apps, but has documented gaps around APIs, exports, and viewer access."
  - topic: "engineering"
    contribution: "Malleable software makes user agency depend on editable tools, composability, and shared data."
why_they_connect: "Both topics turn on whether users can retain control of the artifacts and data they create as they move between tools."
where_it_breaks:
  - "A reliable, documented export and publishing API lets users migrate apps and data with little friction."
  - "Most users consistently prefer a hosted, closed workflow even when a practical exit path is available."
evidence:
  - id: "clm-b3ad258c6f"
    topic: "product"
    role: "contribution"
    title: "ChatGPT Sites: Capabilities, Updates, and Remaining Limits"
    url: "https://stacktr.ee/blog/what-is-chatgpt-sites"
    domain: "stacktr.ee"
    captured_at: "2026-09-25"
    why_it_matters: "It identifies concrete Sites constraints, including absent documented APIs and export behavior, that make portability a measurable concern."
  - id: "clm-9f99f58615"
    topic: "engineering"
    role: "contribution"
    title: "Malleable Software: Giving Users Agency to Shape Their Tools"
    url: "https://www.inkandswitch.com/essay/malleable-software/"
    domain: "inkandswitch.com"
    captured_at: "2026-09-28"
    why_it_matters: "It supplies the user-agency case for composable tools and shared data as the basis of software malleability."
revisions:
  - version: 1
    date: "2026-12-06"
    change_type: "initial"
    summary: "Initial cross-topic synthesis connecting engineering, product."
---

Conversational app builders make creation feel effortless, but that is only one part of user agency. ChatGPT Sites offers publishing and management, yet its documented limits include no public publishing API and undocumented export behavior; invited viewers also need ChatGPT accounts. The easier it is to create an app inside one platform, the easier it is to mistake convenience for ownership.

Malleable software argues for tools that can be edited, composed, and made to share data. That vision depends on users being able to take what they build into other tools, not just customize it in place. If AI lowers the cost of making software but raises the cost of leaving, it broadens creation while concentrating control.
