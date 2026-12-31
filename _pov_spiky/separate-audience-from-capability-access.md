---
layout: pov_spiky
pov: true
title: "AI-built apps need capability-level access controls, not just audience-level sharing."
id: "separate-audience-from-capability-access"
status: "active"
topics:
  - "engineering"
  - "product"
claim: "AI-built apps need capability-level access controls, not just audience-level sharing."
implication: "Test whether an invited viewer can use only the app functions intended for them, especially when it connects to plugins or private services. Make publishing contingent on a review of both who can enter and what each role can do."
updated_at: "2026-12-08"
evidence_refreshed_at: "2026-12-08"
topic_contributions:
  - topic: "product"
    contribution: "Sites combines multiple audience-sharing modes with connected apps and private-service tunnels, while making owners responsible for shared content."
  - topic: "engineering"
    contribution: "MCP can expose narrowly scoped operations, providing a model for limiting what a connected client can do."
why_they_connect: "Both app publishing and tool integration create risk when access to a user or client is mistaken for permission to every underlying capability."
where_it_breaks:
  - "If Sites already enforces fine-grained, role-specific permissions for every connected capability and makes them clear to publishers, the proposed gap is smaller."
  - "For apps with no connected services, private data, or consequential actions, audience-level sharing may be sufficient."
evidence:
  - id: "clm-46eae99ce4"
    topic: "product"
    role: "contribution"
    title: "ChatGPT Sites: Creation, Publishing, Access, and Management"
    url: "https://help.openai.com/en/articles/20001339-creating-and-managing-chatgpt-sites"
    domain: "help.openai.com"
    captured_at: "2026-09-25"
    why_it_matters: "It establishes that Sites combines sharing choices with connected apps, private-service tunnels, and owner responsibility."
  - id: "clm-4bd096099d"
    topic: "engineering"
    role: "contribution"
    title: "Where MCP Helps in Production—and Where It Doesn’t"
    url: "https://news.ycombinator.com/item?id=49548600"
    domain: "news.ycombinator.com"
    captured_at: "2026-09-04"
    why_it_matters: "It identifies narrowly scoped operations as a core security and usability benefit of MCP."
revisions:
  - version: 1
    date: "2026-12-08"
    change_type: "initial"
    summary: "Initial cross-topic synthesis connecting engineering, product."
---

A site’s sharing setting answers who can view it; it does not, by itself, explain which connected services or actions that audience can reach. ChatGPT Sites supports connected apps and private-service tunnels alongside invited or public sharing, and places responsibility for shared content on the owner. That combination makes the boundary between audience access and backend capability a consequential publishing question.

MCP’s production value comes partly from exposing narrowly scoped operations, not merely connecting an agent to a system. Apply the same principle to AI-built apps: define permissions around individual capabilities as well as viewers. This is not a claim that Sites lacks such controls; it is a test for whether its publishing model makes them visible and enforceable.
