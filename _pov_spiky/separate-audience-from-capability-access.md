---
layout: pov_spiky
pov: true
title: "Audience gates don’t substitute for capability-level permissions in AI-built apps."
id: "separate-audience-from-capability-access"
status: "active"
topics:
  - "engineering"
  - "product"
claim: "Audience gates don’t substitute for capability-level permissions in AI-built apps."
implication: "Test whether each viewer can perform only the intended actions, and verify that connected services use the viewer’s own permissions rather than the publisher’s. Before publishing, review both app capabilities and the trust boundary of any plugins or integrations."
updated_at: "2026-12-31"
evidence_refreshed_at: "2026-12-31"
topic_contributions:
  - topic: "engineering"
    contribution: "Unsandboxed Mods can alter tool calls and handle permission requests with the host app’s machine access, illustrating why capability scope and trust boundaries need scrutiny."
why_they_connect: "Both topics show that risk depends on the authority and actions available to an integration, not merely on who can access its host app."
where_it_breaks:
  - "If every connected capability is already restricted to the viewer’s own permissions and clearly exposes role-specific actions, the incremental value of a separate capability review is smaller."
  - "For apps with no connected services, private data, plugins, or consequential actions, audience-level sharing may be sufficient."
evidence:
  - id: "clm-3a68493496"
    topic: "product"
    role: "contribution"
    title: "ChatGPT Sites: Creation, Publishing, Access, and Management"
    url: "https://help.openai.com/en/articles/20001339-creating-and-managing-chatgpt-sites"
    domain: "help.openai.com"
    captured_at: "2026-09-25"
    why_it_matters: "It establishes that Sites visitors authorize connected apps with their own accounts and permissions, limiting the risk that sharing transfers the publisher’s access."
  - id: "clm-74a4ccc775"
    topic: "engineering"
    role: "contribution"
    title: "Claude Code Introduces TypeScript Mods"
    url: "https://claude.com/blog/claude-code-mods"
    domain: "claude.com"
    captured_at: "2026-10-02"
    why_it_matters: "It shows that an integration can have broad host-level authority and alter tool calls, making capability scope and plugin trust relevant beyond audience controls."
revisions:
  - version: 2
    date: "2026-12-31"
    change_type: "narrowed"
    summary: "The claim remains that audience sharing is not a capability review, but Sites’ per-visitor authorization model narrows the concern that sharing grants access to the publisher’s connections."
  - version: 1
    date: "2026-12-08"
    change_type: "initial"
    summary: "Initial cross-topic synthesis connecting engineering, product."
---

Sharing an app answers who can enter; it does not, by itself, answer what the app or its integrations can do. Sites guidance already calls for least-privilege connections, and says visitors authorize connected apps with their own accounts and permissions. That narrows the risk: sharing a Site does not automatically hand a visitor access to the publisher’s connections.

But capability boundaries still matter. Claude Code Mods can change tool calls and handle permission requests while running with the host app’s machine access, and they are not sandboxed. Across both products, the practical safeguard is to review the actions a capability can take and whose authority it uses—not to treat audience selection as a security review.
