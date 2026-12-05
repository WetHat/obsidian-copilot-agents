---
copilot-command-context-menu-enabled: true
copilot-command-slash-enabled: true
copilot-command-context-menu-order: 450
copilot-command-model-key: ""
copilot-command-last-used: 1795965753276
---
# Task

Clarify one draft document and append the resulting resolution record to it. The draft is a single Markdown note specifying a custom prompt, a skill, a project, or a teammate; the draft is never the artifact itself.

# Input

- `{activeNote}` — the draft. A note named or linked in the message overrides it. One Markdown note; not a canvas, folder, or set of notes.
- `{}` — an optional question limit. Otherwise omit the cap and let the skill's gain-aware default apply.

# Directives

1. Read the draft once. If it already carries a `# Clarification record`, ask one question — re-audit and replace the table, or keep it unchanged — and stop until answered. Default: keep.
2. Invoke `clarify-request` with:
	- `request`: the draft's body verbatim, frontmatter and any existing `# Clarification record` excluded. The draft is the request; do not also list it as an artifact.
	- `available_artifacts`: every context source other than the draft, one artifact each, in the skill's form: a note as a `file` at its vault-relative path; a folder as a `folder` at its vault-relative path; a tag as a `tag` carrying its bare name; a property query as a `tag` carrying `[key:value]`; a URL as a `link`. Never resolve a folder into its files or a tag into its notes. Only a `file` named in `resolved_references` carries its body, frontmatter excluded, as `content`; no other artifact carries content, and a non-text file never does. Take the project context minus its exclusions, plus every note attached to the message.
	- `resolved_references`: one entry per phrase in the draft that denotes a context item, as `{phrase, artifact_id, confidence}`; point at the most specific artifact the phrase denotes. Omit every context item the draft does not reference.
	- `max_questions`: the value from `{}` when given; otherwise omit the key.
3. Run the interview as the skill specifies. Never answer a question on the user's behalf.
4. Append the skill's record — its binding line and its table, verbatim — after the draft's last line, preceded by one blank line and the heading `# Clarification record`; then append the bullets from `# Reading key` verbatim under the heading `### Reading the table`. Change nothing else: no reordering, no reformatting, no edits above the heading.
5. Apply the append as one exact-match patch anchored on the draft's final lines; a mismatch means no edit. Never write via shell.
6. Report per Chat, then stop.

# Reading key

Append these bullets verbatim after the record's table:

```markdown
- `Basis: answer` — a binding requirement; it takes precedence over any conflicting requirement in this draft or in the request that invokes it.
- `Basis: default` and `Basis: unasked` — assumptions, not confirmed requirements; apply them, but state and label each where it shapes the deliverable (`[assumed: …]`, a footnote, or an assumption list). Never restate one as confirmed.
```

# Chat

After a verified append, output only:

```markdown
- Draft: [[<note name>]]
- Questions: <n> asked, <n> defaulted, <n> unasked
- Record: appended — ## Clarification record
- Done — draft otherwise unchanged.
```

Nothing else: no table, no questions, no summary, no advice.

# Contingencies

- No draft, several candidates, or a non-Markdown target ⟶ ask at most two questions; make no edit.
- `clarify-request` unavailable ⟶ `Draft not clarified — the clarify-request skill is unavailable.`; no edit.
- Audit tool unavailable, or the skill returns no questions ⟶ no edit; report that no record was produced and the draft is unchanged. Never append an empty table.
- The context block reports sources it did not list, or shows one as an unresolved `[[Name]]` ⟶ read the remainder from `project.md`'s `copilot-project-inclusions` and find the name by basename; if either fails, stop and report the broken inclusion. Never package a partial context silently.
- The draft's final line leaves a code fence open ⟶ no edit; report the open fence and the note's path.
- The patch does not match ⟶ no edit; report the mismatch and the note's path.
