---
layout: pov_spiky
pov: true
title: "For AI-built apps, generation speed is table stakes; portability across code, data, and workflows determines whether users can truly shape them."
id: "portability-is-the-ai-app-test"
status: "active"
topics:
  - "engineering"
  - "product"
claim: "For AI-built apps, generation speed is table stakes; portability across code, data, and workflows determines whether users can truly shape them."
implication: "Build and publish a small app in ChatGPT Sites, then test whether its code, data, and workflows can be reused elsewhere—not just whether the app can be hosted elsewhere. Measure time, data loss, and undocumented or blocked interfaces as product defects."
updated_at: "2026-12-31"
evidence_refreshed_at: "2026-12-31"
topic_contributions:
  - topic: "engineering"
    contribution: "Malleable software contributes the standard of user agency: tools should be editable and able to work with shared data and other tools."
  - topic: "product"
    contribution: "ChatGPT Sites supplies a concrete portability test case, with undocumented export behavior and no documented public publishing API."
why_they_connect: "Both topics show that user control depends on whether software and its data can be adapted and connected beyond the tool that created or hosts them."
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
    why_it_matters: "It directly distinguishes generated code from malleability, which also requires adapting tools and connecting them to shared data and workflows."
  - id: "clm-b3ad258c6f"
    topic: "product"
    role: "contribution"
    title: "ChatGPT Sites: Capabilities, Updates, and Remaining Limits"
    url: "https://stacktr.ee/blog/what-is-chatgpt-sites"
    domain: "stacktr.ee"
    captured_at: "2026-09-25"
    why_it_matters: "It identifies Sites' undocumented export behavior and lack of a documented public publishing API as concrete portability risks."
  - id: "clm-46eae99ce4"
    topic: "product"
    role: "contribution"
    title: "ChatGPT Sites: Creation, Publishing, Access, and Management"
    url: "https://help.openai.com/en/articles/20001339-creating-and-managing-chatgpt-sites"
    domain: "help.openai.com"
    captured_at: "2026-09-25"
    why_it_matters: "It notes that database changes may not be reversed by restoring code, reinforcing the need to test data portability separately."
revisions:
  - version: 2
    date: "2026-12-31"
    change_type: "narrowed"
    summary: "The portability thesis still holds, but the evidence sharpens portability from host migration alone to reuse of code, data, and workflows."
  - version: 1
    date: "2026-12-06"
    change_type: "initial"
    summary: "Initial cross-topic synthesis connecting engineering, product."
---

AI can make creating an app feel effortless, but creation alone does not give users lasting agency. Malleable software depends on being able to adapt tools and connect them to shared data and workflows; an app that cannot travel or interoperate is still a silo, however quickly it was generated.

ChatGPT Sites makes that distinction practical: it offers hosting and app features, but the evidence says export behavior is undocumented and there is no documented public publishing API. The sharper test is therefore not simply “Can I move this app?” but “Can I carry forward and recombine what it does and the data it uses?”
