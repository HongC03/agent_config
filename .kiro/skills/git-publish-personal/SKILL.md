---
name: git-publish-personal
description: Prepare reviewed Git add, commit, and push commands for the current branch without executing them.
disable-model-invocation: true
argument-hint: "[optional commit message]"
---

# Personal Git Publish Preparation

Prepare, but never execute, Git staging, commit, and push commands for the current repository.

## Safety rules

- Use read-only Git commands only: `git rev-parse --show-toplevel`, `git status --short --branch`, `git branch --show-current`, `git diff --stat HEAD`, `git diff --name-status HEAD`, and `git ls-files --others --exclude-standard`.
- Never run `git add`, `git commit`, `git push`, `git reset`, `git clean`, or any command that changes Git state.
- Never include secrets, credentials, tokens, private keys, or sensitive file contents in the response.
- Do not infer or invent a branch name; use the current branch reported by Git.
- Do not include an untrusted branch name or commit message unquoted in shell commands. Use shell-safe quoting in the displayed commands.

## Workflow

1. Confirm the current directory is inside a Git work tree with `git rev-parse --show-toplevel`.
2. Inspect the current branch and working-tree summary with the read-only commands above.
3. If there are no changed or untracked files, report `No Git changes` and stop.
4. Draft one concise imperative commit message. If the caller supplied a message, use it after checking that it does not contain secrets. Otherwise infer it from the read-only change summaries. Prefix it with the current branch name followed by ` - `, unless the caller explicitly supplied a fully formatted message.
5. Determine the remote push target as `origin` and the current branch as reported by Git. If the branch is empty or detached, report that manual review is required and stop.
6. Show the proposed commands only, in this order:

```sh
git add .
git commit -m '<reviewed commit message>'
git push origin '<current branch>'
```

7. Clearly state that the commands were not executed and that the user must review staged scope, sensitive files, the commit message, and the push target before running them manually.
