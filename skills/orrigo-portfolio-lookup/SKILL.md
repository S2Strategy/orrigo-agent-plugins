---
name: orrigo-portfolio-lookup
description: Answer questions about the firm's AUM, net flows, composite performance, attribution, holdings and portfolio characteristics in the conversation, from Orrigo's figures with their as-of dates, for anyone who needs a number. Use when the user says "what is our AUM", "how much do we manage", "how did the strategy perform", "what were the returns in the quarter", "what drove performance", "what are our top holdings", "what is the tracking error", or asks any question answered with a portfolio number. For a presentation use orrigo-client-deck; for a questionnaire use orrigo-rfp-response; for a written answer use orrigo-answer-finder.
---

# Portfolio lookup

Answer questions about the firm's AUM, net flows, composite performance, attribution, holdings and portfolio characteristics in the conversation, from Orrigo's figures with their as-of dates, for anyone who needs a number.

Use this skill when the user says "what is our AUM", "how much do we manage", "how did the strategy perform", "what were the returns in the quarter", "what drove performance", "what are our top holdings", "what is the tracking error", or asks any question answered with a portfolio number.

Call `get_workflow('portfolio-lookup')` first and follow the returned procedure.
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
