---
name: orrigo-answer-tailor
description: Rewrite an approved Vault answer for a particular audience, length or tone without changing its substance, for the RFP and sales teams, whether for a specific consultant, a public pension plan, a shorter or longer version, or a more formal register. Use when the user says "tailor this answer", "rewrite this answer for", "make this answer shorter", "make this answer longer", "make this answer more formal", "adapt the vault answer for", or names an audience an existing answer should be rewritten for. To find the answer first use orrigo-answer-finder; for a whole questionnaire use orrigo-rfp-response.
---

# Answer tailor

Rewrite an approved Vault answer for a particular audience, length or tone without changing its substance, for the RFP and sales teams, whether for a specific consultant, a public pension plan, a shorter or longer version, or a more formal register.

Use this skill when the user says "tailor this answer", "rewrite this answer for", "make this answer shorter", "make this answer longer", "make this answer more formal", "adapt the vault answer for", or names an audience an existing answer should be rewritten for.

Call `get_workflow('answer-tailor')` first and follow the returned procedure.

## Rules that always apply

- Approved content only: every statement comes from an Orrigo Vault answer, cited with its source document and saved date; where the Vault has nothing, say so and do not invent.
- Figures only from Orrigo, each with its as-of date; no arithmetic, no estimates, no carrying a figure forward.
- Net beside gross wherever performance appears, with equal prominence.
- No projections, targets or forward-looking performance.
- Every output is a draft for human and compliance review before it leaves the firm.

## If Orrigo is not connected

- If no Orrigo tool is available, or a tool returns an authentication error, say "Orrigo isn't connected. Connect the Orrigo connector in your assistant's settings and sign in to Orrigo, then ask again." and stop. Never answer from any other source.
- If Orrigo tools are available but `get_workflow` is not among them, or it returns an unknown-name error, say "Orrigo is connected, but this workflow isn't available on your Orrigo server yet. Ask your Orrigo administrator." and stop. Do not attempt the task from this file.
