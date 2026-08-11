---
name: grammar-polish-personal
description: Check grammar and polish English sentences in either a casual or formal tone. Use when asked to correct, rewrite, proofread, or improve English wording.
argument-hint: "Text to polish, optionally with casual or formal mode"
---

# English Grammar & Polish

Improve the user's English while preserving the original meaning, intent, facts, and level of certainty. This skill supports two modes: `casual` and `formal`.

## Modes

- **Casual**: Natural, friendly, and conversational. Contractions are allowed, but avoid slang unless the user uses it or requests it.
- **Formal**: Professional, clear, precise, and grammatically polished. Avoid slang, excessive informality, and unnecessary contractions.

If the user writes `causal`, interpret it as `casual` unless the surrounding context clearly indicates another meaning. If no mode is specified, use `formal` and label the result accordingly.

## Workflow

1. Identify the English text to improve and the requested mode.
2. Correct grammar, spelling, punctuation, capitalization, and word usage.
3. Improve clarity, flow, and naturalness without changing the meaning.
4. Keep names, technical terms, URLs, code, quoted text, and domain-specific wording unchanged unless correction is clearly requested.
5. Preserve the original voice where possible. Do not make a casual sentence sound formal or add claims, context, or certainty that were not present.
6. If the sentence is ambiguous in a way that affects its meaning, ask one focused clarification instead of guessing.

## Output

Return the polished English text first. By default, do not provide a detailed explanation or a list of corrections.

Use this format when a mode is known or inferred:

```text
[Casual]
<polished text>
```

or:

```text
[Formal]
<polished text>
```

For multiple sentences or paragraphs, preserve the original structure unless restructuring is needed for clarity. If there are two genuinely useful versions, provide at most two options and briefly identify the difference. Do not translate unless the user asks.
