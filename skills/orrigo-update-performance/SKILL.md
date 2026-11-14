---
name: orrigo-update-performance
description: Update the performance and strategy figures in an existing presentation to the latest period from Orrigo, for whoever owns the deck, covering account value and flows, returns against the benchmark, attribution, top holdings and portfolio characteristics, without changing anything else. Use when the user says "update the performance numbers", "update the strategy numbers", "refresh the figures in this deck", "update the performance slides", or "roll the figures forward to the latest quarter". To build or refresh a whole deck use orrigo-client-deck; for a number in conversation use orrigo-portfolio-lookup.
---

# Update performance

Update the performance and strategy figures in an existing presentation to the latest period from Orrigo, for whoever owns the deck, covering account value and flows, returns against the benchmark, attribution, top holdings and portfolio characteristics, without changing anything else.

Use this skill when the user says "update the performance numbers", "update the strategy numbers", "refresh the figures in this deck", "update the performance slides", or "roll the figures forward to the latest quarter".

Call `get_workflow('update-performance')` first and follow the returned procedure.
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
