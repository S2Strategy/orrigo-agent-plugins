---
name: orrigo-newsletter
description: Draft the firm's periodic sales-enablement newsletter for its sales team and external distributors, from approved content and Orrigo's figures. Use when the user says "draft the newsletter", "write this month's sales newsletter", "draft the sales update", "what goes in the newsletter", or "the monthly update for the sales team". For a client-facing presentation use orrigo-client-deck; for a single number use orrigo-portfolio-lookup.
---

# Newsletter

Draft the firm's periodic sales-enablement newsletter for its sales team and external distributors, from approved content and Orrigo's figures.

Use this skill when the user says "draft the newsletter", "write this month's sales newsletter", "draft the sales update", "what goes in the newsletter", or "the monthly update for the sales team".

Call `get_workflow('newsletter')` first and follow the returned procedure.
For figures use the Vault first; only when it holds no figure of that kind call `get_firm_figures`, and use `lookup_firm_data` only for a metric that tool does not cover.

## Rules that always apply

- Approved content only: every statement comes from an Orrigo Vault answer, cited with its source document and saved date; where the Vault has nothing, say so and do not invent.
- Figures only from Orrigo, each with its as-of date; no arithmetic, no estimates, no carrying a figure forward.
- Net beside gross wherever performance appears, with equal prominence.
- No projections, targets or forward-looking performance.
- Every output is a draft for human and compliance review before it leaves the firm.

## If Orrigo is not connected

- If no Orrigo tool is available, or a tool returns an authentication error, say "Orrigo isn't connected. Connect the Orrigo connector in your assistant's settings and sign in to Orrigo, then ask again." and stop. Never answer from any other source.
- If Orrigo tools are available but `get_workflow` is not among them, or it returns an unknown-name error, say "Orrigo is connected, but this workflow isn't available on your Orrigo server yet. Ask your Orrigo administrator." and stop. Do not attempt the task from this file.
