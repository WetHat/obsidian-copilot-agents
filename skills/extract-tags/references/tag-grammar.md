# Tag Grammar

Tags are flat and unqualified. Each tag names either a particular thing or a
topic; the name itself carries the distinction. No prefix, suffix, namespace, or
separate property is used.

- **Entity** — the canonical proper name of one particular thing, with no added
  descriptor. Examples: `Python`, `NodeJs`, `GitHub`, `OpenAI`, `PostgreSQL`,
  `MCP`.
- **Concept** — a common noun, gerund, or descriptive phrase naming a class,
  practice, property, or activity. Examples: `Programming`, `PromptEngineering`,
  `KnowledgeManagement`, `Databases`, `Security`.
- **Entity-specific concept** — entity name followed by a descriptor, used only
  when the generic concept would misdescribe the note. Example:
  `NodeJsProgramming` for patterns specific to programming in Node.js. A general
  introduction to Node.js takes `NodeJs` and `Programming`, not the compound.
- **Official names stay whole.** Keep a product or service name that contains an
  entity: `GitHubActions`, `DockerCompose`, `JupyterNotebook`,
  `PowerShellGallery`, `VisualStudioCode`. Do not split a name that identifies
  one product.
- **No fused tags.** Do not write `N8nWorkflows`, `VSCodeExtensions`,
  `WindowsSecurity`, or `OpenAIApi`. Split them into the entity and the concept.
- **No namespaces.** Do not use `/` in a tag. `Obsidian/API` is wrong; `Obsidian`
  and `API` are right.
- **No genre tags.** Do not return `Tutorial`, `Reference`, `Manual`, `Ebook`,
  `DeepDive`, `Comparison`, `FAQ`, or `CheatSheet`. `type` records the document
  form; a tag answers "what is this about?".
- **Acronyms take the semantic test.** `MCP` names a protocol (entity); `LLM`
  names a class (concept); `RAG` names a technique (concept); `A2A` names a
  protocol (entity).

## Boundary test

When a candidate is unclear, ask where its name would appear. A name that would
have one product page, one repository, or one official home is an entity. A name
that would appear as a heading in a table of contents is a concept.