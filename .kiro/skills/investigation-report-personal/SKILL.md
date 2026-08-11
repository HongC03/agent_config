---
name: investigation-report-personal
description: Write stakeholder-friendly investigation summaries with clear recommendations, concise conclusions, and technical details explained in plain language.
argument-hint: "Investigation topic, ticket, evidence, or source material"
---

# Investigation Report

Create a concise Markdown investigation summary for a mixed or primarily non-technical audience. Preserve useful technical evidence, but explain it in plain language and avoid exposing implementation details that do not support the finding.

## When to use

Use this skill when the user asks for an investigation summary, research summary, technical assessment, ticket summary, root-cause discussion, or recommendation document.

## Core style

- Lead with the purpose, main finding, and recommendation.
- Write for a non-technical reader unless the user explicitly requests an engineering-level report.
- Use clear, professional, direct language.
- Make a clear recommendation rather than ending with only observations.
- Include a concise conclusion and recommended next steps by default.
- Keep the report focused on the requested investigation. Do not add unrelated production history, ticket history, or implementation details.
- Preserve the exact ticket title, ticket number, and supplied references when available.
- Do not include local machine paths, branch names, workstation details, personal configuration, or other environment-specific information unless the user explicitly asks for them.
- Do not expose credentials, tokens, private links, personal data, or secrets. Redact sensitive values when necessary.

## Technical detail policy

Do not remove technical information entirely. Include technical details when they help explain:

- What was investigated.
- What evidence supports the finding.
- Why a proposed approach may help.
- What risks or limitations remain.
- How the result should be validated.

Translate technical details into plain language first. For example:

- Prefer “process records progressively instead of holding the complete result in memory” over a raw method or class name.
- Prefer “reduces memory-management work” before discussing garbage collection or object allocation.
- Prefer “the database search still determines part of the total time” over low-level query or driver terminology.

Avoid raw code identifiers, exception names, callback names, stack traces, and code snippets unless the user explicitly requests implementation detail or the identifier is essential to reproduce or resolve the issue. If a technical term is necessary, explain it in the same sentence.

## Recommended structure

Adapt the structure to the available evidence, but normally include:

1. **Title** — Preserve the exact ticket or research title when supplied.
2. **Summary** — State the investigation purpose, main finding, and recommendation in a few paragraphs.
3. **Scope or approach** — Briefly explain what was reviewed or proposed. Omit broad background unless it is necessary to understand the finding.
4. **Key findings** — Use short subsections or bullets. Separate confirmed evidence from interpretation.
5. **Technical explanation** — Explain the relevant mechanism in plain language while retaining supporting technical detail.
6. **Impact, risks, or limitations** — State what the finding does and does not prove.
7. **Recommended direction** — Give a specific, actionable recommendation.
8. **Validation or next steps** — Identify the measurements, tests, or follow-up work needed.
9. **Conclusion** — Restate the recommendation and current confidence.
10. **References** — Include supplied ticket links or source references without adding private local paths.

Do not force every section when the source material is small. Keep headings and tables only when they improve scanning.

## Evidence and certainty

- Distinguish confirmed results from expected benefits, hypotheses, and open questions.
- Use wording such as “the evidence shows,” “the investigation suggests,” “is expected to,” or “must be confirmed through testing” accurately.
- Do not claim that an optimization improves performance unless measurements support it.
- Explain important limitations. For example, an application optimization may reduce application CPU usage without improving database time or total completion time.
- If evidence is missing or contradictory, state that clearly and recommend the next measurement rather than guessing.

## Recommendation style

Make the recommendation explicit and easy to find. Use wording such as:

- “Recommendation: proceed with …”
- “Recommendation: do not include … in this release.”
- “Recommended next step: measure … before deciding.”

When several options exist, briefly compare them and select one. State the reason, expected benefit, and main risk.

## Workflow

1. Identify the ticket title, investigation question, intended audience, scope, evidence, and requested output format.
2. Remove unrelated background and environment-specific details.
3. Extract confirmed findings, likely explanations, expected benefits, risks, and unresolved questions.
4. Draft the summary and recommendation first.
5. Add only the technical explanation needed to support the recommendation, translating terminology for non-technical readers.
6. Add validation criteria and next steps.
7. Check that the report does not overstate certainty or include unnecessary code-level details.
8. If a required fact is missing, ask one focused clarification; otherwise proceed using clearly labeled assumptions.

## Output

Default to Markdown. Keep the report concise, readable, and suitable for copying into a ticket or sharing with stakeholders. Use plain paragraphs, bullets, and simple tables. Return the completed report rather than a discussion of how it was written.
