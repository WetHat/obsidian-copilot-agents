---
copilot-command-context-menu-enabled: false
copilot-command-slash-enabled: true
copilot-command-context-menu-order: 450
copilot-command-model-key: ""
copilot-command-last-used: 1795965753276
---
# Task

Clarify one draft document and append the resulting resolution record to it. The draft is a single Markdown note specifying a custom prompt, a skill, a project, or a teammate; the draft is never the artifact itself.

# Input

- `{activeNote}` — the draft. A note named or linked in the message overrides it. One Markdown note; not a canvas, folder, or set of notes.
- `{}` — an optional question limit. Otherwise omit the cap and apply the gain policy in step 3.

# Directives

1. Read the draft once. If it already carries a `## Clarification record`, ask one question — re-audit and replace the table, or keep it unchanged — and stop until answered. Default: keep.
2. Invoke `clarify-request` with:
	- `request`: the draft's body verbatim, frontmatter and any existing `## Clarification record` excluded. The draft is the request; do not also list it as an artifact.
	- `available_artifacts`: every context source other than the draft, one artifact each, in the skill's form: a note as a `file` at its vault-relative path; a folder as a `folder` at its vault-relative path; a tag as a `tag` carrying its bare name; a property query as a `tag` carrying `[key:value]`; a URL as a `link`; a runtime placeholder the draft declares, as an artifact whose `name` is the token verbatim (`{activeNote}`) and whose `type` is the kind of value it supplies (`file` for a note, `folder` for a folder), carrying no `content`, never resolved to a note, and resolved only by its `resolved_references` entry. Never resolve a folder into its files, a tag into its notes, or a placeholder into a note. Only a `file` named in `resolved_references` carries its body, frontmatter excluded, as `content`; no other artifact carries content, and a non-text file or a placeholder never does. Take the project context minus its exclusions, plus every note attached to the message and every runtime placeholder the draft declares.
	- `resolved_references`: one entry per phrase in the draft that denotes a context item or a declared placeholder, as `{phrase, artifact_id, confidence}`; point at the most specific artifact the phrase denotes, and for a placeholder use the token as written as the phrase. Every declared placeholder gets an entry; without it the placeholder is unresolved. Omit every context item the draft does not reference.
3. Read the skill's questionnaire. If it is `Request audit unavailable…` or `No questionnaire…`, apply the matching contingency and stop. Otherwise apply the cap in this order: a limit stated in the draft; `{}` when given; otherwise `critical` and `high` uncapped, `medium` to 3, `low` never. "As many as needed" lifts the cap. Ask in the questionnaire's order, skipping any question whose default option is the only sensible reading here.
4. Ask one question per message, headed `Question <n> of <total> ⏫<gain>`, with `<gain>` the block's gain verbatim: the reason as one short clause, then the question as a blockquote (`> <question>`), its options as a numbered list with what each costs and `[default]` on the flagged option, then ==`default`== → the flagged option's text and ==`done`== → stop and default the rest. Say once: a number picks an option; other text is a custom answer.
5. Record each reply: a number picks that option; `default` or `skip` takes the flagged option's text; any other text is the answer, verbatim; an empty or out-of-range reply takes the default. Name the chosen option by its text, never its number.
6. `done` or `stop` ends the interview immediately, even at question 1. Every question not put to the user takes its default option's text with basis `unasked`.
7. Reconcile the rows that will shape the deliverable: read `answer`, `default`, and `unasked` rows as a set. If two cannot hold together — incompatible windows, tolerances, budgets, scopes, or priorities — do not average them or execute under both. A `default`/`unasked` row conflicting with an `answer` yields and is revised, not asked. A conflict among `answer` rows takes one tie-breaker in the step 4 format, naming the conflict, the readings it excludes, and the safer reading as its default; record it as a new `critical` row.
8. Render the record: the binding line and the table below, one row per valid question returned or raised in reconciliation, asked or not. `Basis`: `answer` (selected or stated), `default` (asked and defaulted, or handed back), `unasked` (never put to the user). A default is never restated as confirmed. If the interview ended on `done`, head the table `Interview ended early — <n> unanswered, all defaulted.`
9. Append the record — the binding line, the table, and the reading key — after the draft's last line, preceded by one blank line and the heading `## Clarification record`; then the bullets from `# Reading key` verbatim under `### Reading the table`. Change nothing else: no reordering, no reformatting, no edits above the heading.
10. Apply the append as one exact-match patch anchored on the draft's final lines; a mismatch means no edit. Never write via shell.
11. Report per Chat, then stop.

# Record

`Augment the request with these resolutions; where they differ, the resolution wins.`

| #   | Gain                   | Question | Resolution | Basis                    |
| --- | ---------------------- | -------- | ---------- | ------------------------ |
| 1   | critical\|high\|medium\|low | …        | …          | answer\|default\|unasked |

- `answer` rows are constraints; `default` and `unasked` rows are assumptions to state and to label where they shape the deliverable — inline `[assumed: …]`, a footnote, or a headed assumption list. The table alone is not enough.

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
- Running outside Agent Chat — editor, command palette, or Quick Chat — where the skill, the audit tool, or the file write is unavailable ⟶ `Draft not clarified — run /Clarify Draft in Agent Chat.`; no edit.
- `clarify-request` unavailable in Agent Chat ⟶ `Draft not clarified — the clarify-request skill is unavailable.`; no edit.
- The skill returns `Request audit unavailable…` or `No questionnaire…` ⟶ no edit; report that no record was produced and the draft is unchanged. Never append an empty table.
- The context block reports sources it did not list, or shows one as an unresolved `[[Name]]` ⟶ read the remainder from `project.md`'s `copilot-project-inclusions` and find the name by basename; if either fails, stop and report the broken inclusion. Never package a partial context silently.
- The draft's final line leaves a code fence open ⟶ no edit; report the open fence and the note's path.
- The patch does not match ⟶ no edit; report the mismatch and the note's path.
