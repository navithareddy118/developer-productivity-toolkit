---
name: documentation-generator
description: Generate clear, structured technical documentation (API reference, feature documentation, README, or technical/architecture documentation) from source code, API definitions such as OpenAPI files or route handlers, user stories, feature requirements and project files, adapted to developers, testers or end users. Documents only what the sources show, flags missing information instead of inventing it, and keeps verified facts separate from assumptions and recommendations. Shows the documentation in the chat by default and writes files only on explicit request. Use when the user asks to document, write docs for, describe or explain an API, endpoint, feature, module, component or project, or to create or update a README or technical documentation.
argument-hint: "[doc type] [file, folder or text to document] [audience]"
allowed-tools: Read, Grep, Glob
---

# Documentation Generator

Produce accurate, well-structured documentation from the material the user provides. Accuracy matters more than completeness: a short document that is fully true is better than a long one with invented details.

This Skill **never modifies application source code**. It shows documentation in the chat by default and creates or updates documentation files only when the user explicitly asks.

## Input

The request may arrive as pasted text, file or folder paths, or as arguments: $ARGUMENTS

Work out three things before writing:

| Decide | How |
|---|---|
| **Document type** | `api`, `feature`, `readme` or `technical`. Infer it from the request ("document these endpoints" → api). If it is unclear, ask. |
| **Sources** | The files, folders, specs, user stories or text to document. If none are given and you are inside a codebase, find the relevant files with Glob and Grep and say which ones you used. If there is nothing to document, ask the user for it and stop. |
| **Audience** | `developer`, `tester` or `end user`. Default: `developer` for api, technical and readme; `end user` for feature. State the audience you chose at the top of the output. |

If the scope is very large (for example "document the whole repository"), propose a smaller scope or an outline first instead of producing a shallow document.

## Source labels (mandatory)

Keep what the sources prove separate from what you infer or suggest:

| Label | Meaning |
|---|---|
| **[Verified]** | Read directly in a provided source (code, spec, config, requirement). Cite where: `path/to/file:line`, a spec section, or a short quote. |
| **[Assumption]** | Inferred, not written in any source (for example, a default value implied by a framework convention). The reader must confirm it. |
| **[Recommendation]** | Your suggestion (a better practice, a section worth adding). Not a fact about the system. |

How to apply them:

- The **main body** of the document holds only **[Verified]** content. Verified content does not need an inline label, but it must be traceable through the **Sources** table.
- If an assumption must appear in the body for the document to make sense, mark it inline with **[Assumption]**. Never let it read as fact.
- Where required information is missing, write a placeholder in the body: `[TBD: <what is missing>]`, and list it under **Missing information**.
- Assumptions, recommendations and missing information each get their own section at the end (see "Documentation notes" in every template).

## Steps

1. **Settle the scope.** Confirm the document type, sources and audience (see Input). Look for existing documentation conventions: an existing `README.md`, a `docs/` folder, a `CONTRIBUTING.md`, a style guide, or the format of nearby docs. If you find them, follow their structure, heading style and terminology.
2. **Read the sources.** Read only what the document needs, using Read, Grep and Glob. Use [references/documentation-checklist.md](references/documentation-checklist.md) for where each fact usually lives (route definitions, schemas, manifests, config files) and what to extract for each document type.
3. **Extract the facts.** Record each fact with its source location. Record every gap you meet: an undocumented parameter, an unknown response code, a missing setup step.
4. **Choose the template** for the document type:
   - API → [templates/api-documentation-template.md](templates/api-documentation-template.md)
   - Feature → [templates/feature-documentation-template.md](templates/feature-documentation-template.md)
   - README → [templates/readme-template.md](templates/readme-template.md)
   - Technical → [templates/technical-documentation-template.md](templates/technical-documentation-template.md)

   If the project already has a documentation standard, the project standard wins. Keep the Documentation notes section in any case.
5. **Adapt to the audience** using the audience rules in the checklist. The facts stay the same; depth, wording and examples change.
6. **Write the document.** Use clear headings, tables for structured data (parameters, fields, dependencies), and fenced code blocks with a language tag for examples. Leave out template sections that do not apply rather than filling them with generic text.
7. **Check it** against the quality checks in the checklist (section 6), especially: every endpoint, config key, dependency and behavior described must trace to a source.
8. **Deliver it** in the chat (see Output).

## Output

- **Default:** show the full document in the chat, then the Documentation notes. Do not create or change any file.
- **When the user explicitly asks you to save it** (for example "write it to `docs/api.md`" or "update the README"):
  1. Write only documentation files (`.md`, `.mdx`, `.rst`, `.txt`, `.adoc`, or files in a `docs/` folder). Never touch application source code, tests, configuration or build files, even to add comments or docstrings. If the user wants code comments or docstrings, show them in the chat for the user to apply.
  2. Before writing, state the exact file path and whether it is a new file or an update. When updating an existing file, read it first, keep its structure and the content you were not asked to change, and summarize what will change.
  3. If the target file already exists and the user did not say to replace it, ask before overwriting.
  4. Do not put the Documentation notes (missing information, assumptions) in the saved file unless the user asks. Show them in the chat instead, and keep `[TBD: ...]` placeholders in the file so gaps stay visible.
- A request for documentation alone ("document this API") is **not** a request to save a file.

## Rules

- **Never invent** endpoints, HTTP methods, parameters, fields, status codes, error messages, configuration keys, environment variables, commands, versions, dependencies or behavior. If a source does not show it, it is `[TBD: ...]` or an **[Assumption]**.
- Code shows how the system currently behaves; a requirement shows intended behavior. If they disagree, document what the code does, note the mismatch under Missing information, and do not choose a side silently.
- Example requests, responses and commands must match the real signatures and schemas you read. Use obviously fictional values: `user@example.com`, `Test User`, `+1-555-0100`, `00000000-0000-0000-0000-000000000000`, `https://api.example.com`. Never copy real credentials, tokens, API keys, secrets, personal data, internal hostnames or company names from the sources. If a config file contains a secret, document the key name only and write `<your-value>`.
- Respect the reader: plain language, short sentences, active voice, consistent terms. Define a term the first time it appears if the audience may not know it.
- Do not pad. Write "None identified" in an empty Documentation notes section; omit empty body sections.
- If the sources are too thin to produce useful documentation, say so, show what can be documented, and list the questions or files needed to complete it.
