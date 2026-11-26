---
copilot-command-context-menu-enabled: true
copilot-command-slash-enabled: true
copilot-command-context-menu-order: 220
copilot-command-model-key: 3e166e02-ba29-4d85-9205-0ebedac5fb78
copilot-command-last-used: 1794917866833
---
## Task
Explain the provided code snippet with the `explain-code` skill, then return the result as an Obsidian callout.

## Context
- `codeSnippet`: `{}` — the selection; when the selection is empty, the code in the chat message
- `detailMode`: `comprehensive`
- `audienceLevel`: `expert`
- `languageHint`: `auto`

## Requirements
1. Invoke the skill on `codeSnippet` with `detailMode`, `audienceLevel`, and `languageHint` from `Context`.
2. Do not invent, substitute, or infer missing code or context.
3. If `explain-code` is unavailable or fails, return the callout body as a single `Warnings` entry naming the failure; explain nothing yourself.
4. Explain only: do not edit, fix, or rewrite the code; report defects in the explanation.

## Deliverables
Return the skill output as the body of a single callout, with no text outside it and `> ` opening every line:
~~~
> [!explanation]
> {{`explain-code` output}}
~~~