Prompts, skills, teammates, and project instructions for the [Obsidian Copilot](https://github.com/logancyang/obsidian-copilot) plugin.

This repository is a curated collection of reusable AI-assistant assets for use inside an Obsidian vault. The inventories below mirror the tracked contents of the repository.

- **Skills** — 16 parameterized, self-contained `SKILL.md` folders and 1 single-file prompt asset that extend the Copilot agent with specialized capabilities.
- **Custom prompts** — 37 slash-command and context-menu prompts for common writing, rewriting, and analysis tasks.
- **Projects** — 6 persistent project workspaces, each with standing instructions and its own context inclusions.
- **Teammates** — 3 standing roles, each with its own instruction, model, and remembered rules.

# Repository Structure

```text
├── skills/                       # 16 SKILL.md skill folders + 1 single-file prompt asset
├── copilot-custom-prompts/       # 37 slash-command / context-menu prompts
├── projects/                     # 6 Copilot projects (project.md + AGENTS.md + CLAUDE.md)
├── teammates/                    # 3 teammate profiles (instructions.md + face.webp)
├── scripts/mcp-call.ps1          # Generic caller for remote MCP tools
├── system-prompts/               # Migrated custom system prompt
├── .gitignore                    # Excludes local-only assets (see below)
├── README.md
└── LICENSE                       # MIT
```

# Configuration

No MCP configuration file is tracked. The servers the assets expect are registered in the vault's Obsidian Copilot plugin settings (`customConnectors` in `.obsidian/plugins/copilot/data.json`), which is vault-local and not part of this repository:

| Server | Type | Launch | Used by |
| --- | --- | --- | --- |
| `windmill` | remote | `http://localhost/api/mcp/w/obsidian/mcp` | `clarify-request`, `define-term`, `Bookmark`, `Upsert Note Expiration`, `Upsert Note Type`, `Classify Note` |
| `docker-mcp` | local | `docker mcp gateway run --profile obsidian` | `openweather-forecast` |
| `firecrawl` | local | `npx -y firecrawl-mcp` | `define-term`, `Upsert Note Expiration` |
| `ms365` | local | `npx -y @softeria/ms-365-mcp-server --preset mail,onenote` | `triage-inbox` |

The vault also registers a `winget` server (`WindowsPackageManagerMCPServer.exe`), which no tracked asset references. Several skills additionally depend on the `obsidian_cli` tool for indexed vault state and frontmatter writes.

`scripts/mcp-call.ps1` reads an OpenCode-style config (`mcp.servers`) from `copilot/opencode.json` by default. That file is not tracked, so pass `-ConfigPath` to point the script at your own copy. The Windmill server reads its bearer token from the `WINDMILL_MCP_TOKEN` environment variable — or, failing that, from the Copilot plugin settings — and stays unreachable until that token and a local Windmill instance exist.

# Local-Only Assets

`.gitignore` keeps vault-specific material out of this repository, so cloning it does not provide:

- `copilot.md`, `memory/`, and `copilot-conversations/` — the vault index note, saved memories, and archived agent conversation transcripts.
- The Copilot Plus CLI skills: `copilot-web-search`, `copilot-web-fetch`, `copilot-youtube-transcript`, and `copilot-fetch-x`.
- The upstream MIT-licensed Obsidian skills: `obsidian-markdown`, `obsidian-bases`, `json-canvas`, and `obsidian-cli`.
- The local Miyo skills (`miyo-parse`, `miyo-search`) and the publish integrations (`symposium-publish`, `openartifacts-*`).
- Anything matching `*_legacy*`, and per-project build artifacts under `projects/*/outputs/`.

A working vault therefore shows more folders under `skills/` than this repository tracks. The counts and tables below describe only the tracked set.

# Skills

Skills live in `skills/`. Directory-based skills contain a `SKILL.md` and, where needed, cross-platform CLI wrapper scripts or `references/` files. The directory also contains one standalone `.md` prompt asset, listed separately below.

## Obsidian Canvas and Diagrams

| Skill | Description |
| --- | --- |
| `canvas-content` | Resolve a `.canvas` file into a semantic Markdown report for classification, tagging, headline generation, or summarization. Ships `.cmd`, `.sh`, and `.ps1` launchers. |
| `canvas-frontmatter` | Read, set, merge, and remove properties in `.canvas` frontmatter (`metadata.frontmatter`). Requires the Advanced Canvas plugin with metadata compatibility enabled, plus `obsidian_cli`. |
| `compile-cmap` | Extract a renderer-agnostic concept map (CMAP) from prose — concepts, labelled directed relations, clusters, root, levels, and a summary — for rendering in Mermaid or JSON Canvas. |
| `mermaid-diagram` | Choose the optimal Mermaid diagram type for a specification and generate or edit valid Mermaid code. Ships 22 per-diagram-type reference files — flowchart, sequence, class, state, ER, Gantt, packet, event modeling, treemap, Ishikawa, railroad, and others — plus a syntax reference. |

## Note Content and Metadata

| Skill | Description |
| --- | --- |
| `define-term` | Define a term, abbreviation, or acronym in the sense fixed by the chat context, at the requested depth, as a plain section, cited footnote, or `[!def]` callout. Ships `references/examples.md`. |
| `extract-headline` | Generate a single, objective one-sentence headline from Markdown input. |
| `extract-tags` | Extract unique, semantically central tags from Markdown input. |
| `smart-brevity-summary` | Summarize notes or sections as a smart-brevity callout with a Tease, Lede, Why it matters, and optional Go Deeper links. |
| `link-agent-context-file` | Format a link to a `SKILL.md`, `AGENTS.md`, or `CLAUDE.md` file as a wikilink aliased to its parent folder name. Ships `.cmd`, `.sh`, and `.ps1` launchers. |

## Agent and Session Tooling

| Skill | Description |
| --- | --- |
| `clarify-request` | Audit a request for material ambiguity, interview the user, and record the resolutions that ground it before execution. Calls `windmill_audit_request`; slash-enabled but manual-only (`opencode/autoinvoke: false`). |
| `explain-code` | Explain a code snippet, script, query, configuration, or regular expression step by step, tuned to a detail mode and audience level. |
| `model-name` | Report the model executing the current OpenCode session, resolved from `OPENCODE_SESSION_ID` by querying the OpenCode session database. Ships `.cmd` and `.ps1` launchers. |
| `ponytail` | Apply a lazy-senior-dev discipline to vault work: solve the whole task with the smallest complete change, climbing a reuse ladder before writing anything new. Vendored from an upstream MIT-licensed skill. |

## Web Research

| Skill | Description |
| --- | --- |
| `find-web-resources` | Find web resources for Markdown content and return them as descriptive Markdown links, up to a requested count. |

## Integrations

| Skill | Description |
| --- | --- |
| `openweather-forecast` | Produce a weather forecast for a location through the OpenWeatherMap MCP server in the Docker MCP Toolkit. |
| `triage-inbox` | Summarize unread Outlook mail into grouped triage sections, flagging expired deadlines and obsolete mail. Requires the `ms365` MCP server with a signed-in Microsoft account. |

## Single-File Prompt Asset

`skills/` also holds one standalone Markdown asset. It is not a `SKILL.md` skill: it declares a `## Task`, `## Signature`, and `## Parameters` contract and is invoked through the `|>` skill-invocation operator documented in `system-prompts/`.

| Asset | Description |
| --- | --- |
| `GroupListByTheme.md` | Organize a flat Markdown list into thematic groups under minimal, conventional headings. |

Three tracked skill folders ship CLI wrappers: `canvas-content` and `link-agent-context-file` provide `.cmd`, `.sh`, and `.ps1` launchers, and `model-name` provides `.cmd` and `.ps1`. Each `SKILL.md` documents its own invocation.

# Custom Prompts

`copilot-custom-prompts/` contains 37 prompts for Copilot's slash command and note context menu. Each file carries Copilot frontmatter — `copilot-command-slash-enabled`, `copilot-command-context-menu-enabled`, and `copilot-command-model-key` — so a prompt can be exposed on either surface and pinned to a specific model. Of the 37, 23 are slash-enabled, 19 are context-menu-enabled (5 on both surfaces), and 28 pin a model — 20 by provider/model string and 8 by model UUID.

Filenames use emoji prefixes as a visual grouping cue in the Copilot UI:

| Prefix | Count | Contents |
| --- | --- | --- |
| 🎓 | 3 | Analysis and learning — archetype LLM ranking, article evaluation, image prompts. |
| 🖊️ | 13 | Writing, rewriting, and transformation — rewrite variants (longer, shorter, tweet, structured Markdown, definition, LaTeX, sorted definition list), translations, simplification, abstracts, emojification, Jeopardy-style questions. |
| — | 21 | Note and repository tooling — frontmatter upserts for headline, tags, type, and expiration; folder notes; cited term definitions; PDF outlines, tables of contents, and takeaways; tool inventory; GitHub repo annotation; journal summaries; Flipboard sharing; bookmarking; model ranking; workload reporting; code-block and table rewrites; grammar fixes; inbox triage. |

The filenames in `copilot-custom-prompts/` are the authoritative prompt inventory.

# Projects

`projects/` holds 6 Copilot projects. Each `project.md` carries the project metadata — id, name, description, context inclusions and exclusions, web and YouTube URLs, and created/last-used timestamps. Every project keeps its instructions in an `AGENTS.md` file, paired with a one-line `CLAUDE.md` that imports it (`@AGENTS.md`).

Context inclusions are stored URL-encoded in `project.md`; the note names below are the decoded values.

| Project | Purpose | Context inclusions |
| --- | --- | --- |
| `Classify Note` | Upsert classification data into a note's frontmatter. | `Folders` |
| `Prompt Archetype Assessment` | Match prompt archetype activation to models. | `LLM Scorecard for Prompt Archetypes`, `Prompt Archetypes` |
| `Prompt Factory` | Create a production-ready prompt from a draft specification or prompt. | `Annotated Prompt Template`, `Prompt Operational Quality Checklist (POQC)` |
| `Prompt Perfecter` | Score a prompt or Agent Manifest against POQC, then repair it under approval. | `Prompt Operational Quality Checklist (POQC)` |
| `Skill Factory` | Create production-ready skills. | `Annotated Skill Template`, `Skill Operational Quality Checklist (SOQC)`, `Agent Skills - Specification` |
| `Skill Perfecter` | Validate and score a `SKILL.md` against SOQC, then repair it under approval. | `Skill Operational Quality Checklist (SOQC)` |

The note names above are vault resources, not files in this repository.

# Teammates

`teammates/` holds 3 standing roles. Each folder contains an `instructions.md` — frontmatter with `name`, `title`, `face`, and a `model` object (`baseModelId` plus `effort`) — and the `face.webp` avatar it references.

| Teammate | Role | Model |
| --- | --- | --- |
| `Kit` | Turns sketches into polished Obsidian prose, and revises on request. | `openai/gpt-6.1-terra`, high effort |
| `Tess` | Diagram and concept-map designer; routes to `mermaid-diagram`, `compile-cmap`, and `json-canvas`. | `openai/gpt-6.2-sol`, high effort |
| `Vector` | Adversarial reviewer and stress-tester; reviews artifacts without editing them. | `openai/gpt-6.2-sol`, high effort |

Each instruction is read at the start of every chat with that teammate, so it stays a role definition rather than a procedure: steps and reference material belong in a skill. Kit delegates diagram work to Tess through `ask_teammate`; Tess owns diagram routing while the skills own syntax, and Vector reviews what the others produce.

# Scripts

`scripts/mcp-call.ps1` is a PowerShell 7 generic caller for the MCP tools registered in an OpenCode-style config. Code Mode's `execute` sandbox has no filesystem access, so a tool that needs a file's contents normally receives them as an inlined string — a transport where large payloads have been observed arriving corrupted. The script reads the file from disk and sends it over the server's own transport instead.

```pwsh
pwsh copilot/scripts/mcp-call.ps1 -ListTools
pwsh copilot/scripts/mcp-call.ps1 -Tool windmill_infer_content_type -Arg 'content=@AI/Agents/Foo.md'
```

`-Arg` takes `name=value` and repeats for multiple arguments; a value beginning with `@` reads that file. `-StripFrontmatter` removes YAML frontmatter from `@file` arguments, and `-Raw` prints the tool's text response verbatim. `-Server` selects the server (default `windmill`), and `-ConfigPath` overrides the config location, which defaults to `copilot/opencode.json` — a file this repository does not track. Only `remote` (HTTP/SSE) servers are supported, since `local` servers are stdio child processes and need a different transport.

# System Prompts

`system-prompts/` holds the migrated custom system prompt. `Migrated Custom System Prompt.md` defines two context-specific overrides: an included "Obsidian flavored Markdown" section takes absolute precedence over conflicting formatting guidance, and the `|>` operator invokes a skill on its left operand, so `"Some text" |> ExtractTakeaways(listLimit=2)` is executed and replaced by its result before rendering. That example names an asset this repository no longer tracks; `GroupListByTheme` is the surviving single-file asset that uses the same contract.

# License

[MIT](LICENSE) © 2026 Peter Ernst