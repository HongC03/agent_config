---
name: export-ai-report
description: Save the current AI response as a Markdown or HTML report, organized into inferred category folders under /Users/harrycheung/Desktop/ai-agent-workspace/ai-gen-report.
disable-model-invocation: true
argument-hint: "format=markdown|html [category=<category>] [title=<title>]"
---

# Export AI Report

Save the response being exported as a report on the user's Desktop.

## Output location

Use this fixed root directory:

```text
/Users/harrycheung/Desktop/ai-agent-workspace/ai-gen-report/
```

Put every report in a category subdirectory:

```text
/Users/harrycheung/Desktop/ai-agent-workspace/ai-gen-report/<category>/<filename>.<extension>
```

Create the root and category directories when they do not exist. Before choosing a category, inspect the existing category directories and reuse an existing category when it is a reasonable match. Do not create a new spelling for an existing category.

## Invocation options

Parse options supplied with the skill invocation:

- `format=markdown` or `format=md`: write Markdown. This is the default.
- `format=html`: write a self-contained, readable HTML document.
- `category=<name>`: use this category instead of inferring one from the response.
- `title=<text>`: use this title instead of deriving one from the response.

If the caller supplies only `html`, treat it as `format=html`. If the format is invalid, use Markdown and mention the fallback in the final confirmation. Categories and filenames must be safe directory/file names: lowercase, short, and kebab-case. Use `general` when no useful category can be inferred. Suggested broad categories include `coding`, `debugging`, `architecture`, `git`, `configuration`, `learning`, `planning`, and `general`.

## Content and file naming

1. Export the response requested by the caller. If the caller provides replacement content or identifies a particular response, use that content; otherwise use the most recent complete AI response relevant to the invocation.
2. Preserve the response's meaning and structure. Keep headings, lists, tables, links, and code blocks readable.
3. Infer a concise title from the response unless `title=` is supplied.
4. Use a collision-safe filename such as `YYYYMMDD-HHmmss-<title-slug>.<extension>`. Never overwrite an existing report; add a numeric suffix if necessary.
5. For Markdown, write front matter containing the title, category, and creation time, followed by the response.
6. For HTML, write a complete UTF-8 document with the title, category, creation time, accessible headings, readable styling, escaped text, and properly formatted code blocks. Do not include executable scripts.

## Safety and completion

- Do not export passwords, API keys, access tokens, private keys, session cookies, or other credentials. Redact them and tell the caller that sensitive values were omitted.
- Do not write anywhere outside `/Users/harrycheung/Desktop/ai-agent-workspace/ai-gen-report/` for the report output.
- Use the available file or shell tools to create the file. Verify that the file exists and report its final absolute path, format, and category after writing.
- Do not modify Git state or repository files when running this skill, except for the skill definition itself during its installation.
