---
name: orrigo-rfp-response
description: Draft answers to an institutional RFP, RFI or DDQ being answered for the first time, from the firm's approved answer Vault in Orrigo, for the RFP and sales team to review. Use when the user says "fill the RFP", "answer the RFP", "answer the DDQ", "draft the DDQ", "respond to the questionnaire", "work through the consultant's questions", or asks to continue or finish an RFP already started. For a recurring questionnaire rolled forward from last period use orrigo-ddq-update; for one answer rewritten for an audience use orrigo-answer-tailor; for a single approved answer use orrigo-answer-finder.
---

# RFP response

Draft answers to an institutional RFP, RFI or DDQ being answered for the first time, from the firm's approved answer Vault in Orrigo, for the RFP and sales team to review.

Use this skill when the user says "fill the RFP", "answer the RFP", "answer the DDQ", "draft the DDQ", "respond to the questionnaire", "work through the consultant's questions", or asks to continue or finish an RFP already started.

Call `get_workflow('rfp-response')` first and follow the returned procedure.

## Rules that always apply

- Approved content only: every statement comes from an Orrigo Vault answer, cited with its source document and saved date; where the Vault has nothing, say so and do not invent.
- Figures only from Orrigo, each with its as-of date; no arithmetic, no estimates, no carrying a figure forward.
- Net beside gross wherever performance appears, with equal prominence.
- No projections, targets or forward-looking performance.
- Every output is a draft for human and compliance review before it leaves the firm.

## If Orrigo is not connected

- If no Orrigo tool is available, or a tool returns an authentication error, say "Orrigo isn't connected. Connect the Orrigo connector in your assistant's settings and sign in to Orrigo, then ask again." and stop. Never answer from any other source.
- If Orrigo tools are available but `get_workflow` is not among them, or it returns an unknown-name error, say "Orrigo is connected, but this workflow isn't available on your Orrigo server yet. Ask your Orrigo administrator." and stop. Do not attempt the task from this file.
