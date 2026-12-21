---
name: requirement-analyzer
description: Analyze a software requirement, user story, feature request, ticket or specification and produce a structured report covering scope, actors, functional and non-functional requirements, acceptance criteria, ambiguities, edge cases, dependencies, risks and open questions, keeping stated requirements separate from assumptions and recommendations. Use when the user asks to analyze, review, break down, clarify or find gaps in requirements, or shares a user story or ticket and asks what is missing or unclear.
argument-hint: "[requirement text or file path]"
allowed-tools: Read, Grep, Glob
---

# Requirement Analyzer

Turn a raw requirement into a clear, structured analysis that a team can act on. This Skill is read-only: it never creates, edits or deletes files.

## Input

The requirement may arrive as pasted text, a file path, or as arguments: $ARGUMENTS

- If it is a file path, read the file.
- If no requirement is provided, ask the user for it and stop.

## Source labels (mandatory)

Every item in the report carries exactly one label:

| Label | Meaning |
|---|---|
| **[Stated]** | Written in the requirement. Quote or closely paraphrase the source. |
| **[Assumption]** | Inferred by you, not written in the requirement. Must be confirmed. |
| **[Recommendation]** | Your suggestion to improve the requirement. Not a requirement. |

Never present an Assumption or Recommendation as a confirmed requirement. When unsure, use **[Assumption]**. Only **[Stated]** items may appear under the "Functional requirements" and "Non-functional requirements" headings of the report; everything else goes in its own section.

## Steps

1. **Read the whole requirement.** Restate it in one or two plain sentences.
2. **Identify actors:** who uses or is affected by it.
3. **Extract functional requirements** (FR-1, FR-2...): only what is stated.
4. **Extract non-functional requirements** (NFR-1...): only what is stated. Expected-but-missing qualities become Recommendations.
5. **Review acceptance criteria.** Check that stated criteria are testable. Propose missing ones in Given / When / Then form, labeled **[Recommendation]**.
6. **Find ambiguities** and turn each into a specific, answerable open question.
7. **List edge cases** the requirement does not cover.
8. **Note dependencies and risks.**
9. **Optional: find related code.** Only when working inside a codebase and it helps the analysis. Search read-only with Glob, Grep and Read for areas likely affected. Report file paths as **[Assumption]** ("likely affected"). Skip this step when there is no codebase, and say so in the report.
10. **Apply the checklist** in [references/analysis-checklist.md](references/analysis-checklist.md).
11. **Write the report** in the chat using [templates/report-template.md](templates/report-template.md).

## Rules

- Display the report in the chat only. Do not save it to a file.
- Never modify files.
- Never invent facts. Anything not written in the requirement is an Assumption or a Recommendation.
- Keep it concise. If a section does not apply, write "None identified" rather than padding it.
