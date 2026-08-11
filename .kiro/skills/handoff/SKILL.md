---
name: handoff
description: Compact the current conversation into a handoff document for another agent to pick up.
argument-hint: "[path=<output-directory>]"
disable-model-invocation: true
---

Write a handoff document summarising the current conversation so a fresh agent can continue the work.

## Output path

The caller may provide an output directory with `path=<output-directory>`:

```text
Use handoff path=/Users/example/Documents/ai-handoffs
Use handoff path=~/Documents/ai-handoffs
```

When `path=` is provided, expand `~` and use that directory exactly. Create it if it does not exist. Do not write the handoff into the current workspace unless the caller explicitly requests that directory.

When no path is provided, use the operating system's temporary directory. Use a collision-safe filename such as `YYYYMMDD-HHmmss-<topic-slug>.md`; never overwrite an existing handoff document. Report the final absolute path after saving.

Include a "suggested skills" section in the document, which suggests skills that the agent should invoke.

Do not duplicate content already captured in other artifacts (specs, plans, ADRs, issues, commits, diffs). Reference them by path or URL instead.

Redact any sensitive information, such as API keys, passwords, or personally identifiable information.

If the user passed arguments, treat them as a description of what the next session will focus on and tailor the doc accordingly.
