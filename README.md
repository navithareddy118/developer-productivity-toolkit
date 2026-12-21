# Claude Reusable Toolkit

A collection of reusable [Claude Code](https://docs.claude.com/en/docs/claude-code) Skills and Subagents, organized so they can be packaged and shared as a Claude Code plugin.

> **Status:** Early development. 3 Skills, 2 Subagents.

## Skills

| Skill | What it does | How to call it |
|---|---|---|
| [requirement-analyzer](skills/requirement-analyzer/SKILL.md) | Analyzes a requirement, user story or ticket and reports in the chat: actors, functional and non-functional requirements, acceptance criteria, ambiguities, edge cases, dependencies and risks. Every item is labeled **[Stated]**, **[Assumption]** or **[Recommendation]**. Read-only, with optional code search. | Ask naturally ("analyze this user story") or `/requirement-analyzer <text or file path>` |
| [test-case-generator](skills/test-case-generator/SKILL.md) | Turns a user story, requirement, feature description or specification into structured test cases shown in the chat: positive, negative, boundary, edge-case and validation tests, each with an ID, a priority (**High**, **Medium** or **Low**), preconditions, steps, test data and an expected result. Also gives a coverage matrix and lists missing test scenarios. Every test case is labeled **[Stated]**, **[Assumption]** or **[Recommendation]**. Read-only: never modifies source code. | Ask naturally ("generate test cases for this user story") or `/test-case-generator <text or file path>` |
| [documentation-generator](skills/documentation-generator/SKILL.md) | Generates API, feature, README or technical documentation from source code, API definitions, user stories, requirements and project files, adapted for developers, testers or end users. Documents only what the sources show: gaps become `[TBD]` placeholders and are listed as missing information, and verified facts (with source references) are kept separate from **[Assumption]** and **[Recommendation]** items. Follows existing project doc conventions. Shows the documentation in the chat by default and writes documentation files only when explicitly asked. Never modifies application source code. | Ask naturally ("document the endpoints in `src/routes/` for testers") or `/documentation-generator <doc type> <file, folder or text> <audience>` |

## Subagents

| Subagent | What it does | How to call it |
|---|---|---|
| [code-reviewer](agents/code-reviewer.md) | Reviews source code in any language for bugs and logic errors, security vulnerabilities, performance problems and code-quality issues. Findings are ranked **Critical**, **High**, **Medium** or **Low**, include file and line references, are marked **Confirmed** or **Potential**, and each comes with a suggested fix. Strictly read-only (tools: Read, Grep, Glob). | Ask naturally ("review `src/auth/` for bugs") or "Use the code-reviewer subagent to review …" |
| [qa-analyst](agents/qa-analyst.md) | Evaluates testing quality, coverage and readiness: requirement coverage and traceability, missing positive, negative, boundary and edge-case scenarios, test case quality (steps, test data, expected results), high-risk areas, and failed, blocked or inconclusive execution results. Findings are ranked **Critical**, **High**, **Medium** or **Low** and marked **Confirmed** or **Potential**, and the report ends with an overall verdict: **Ready**, **Needs Improvement** or **Not Ready**. Never claims a test ran without execution evidence. Complements the other components: it identifies gaps but doesn't write test cases (test-case-generator) or review code quality (code-reviewer). Strictly read-only (tools: Read, Grep, Glob). | Ask naturally ("do the tests in `tests/` cover the requirements in `docs/login.md`?") or "Use the qa-analyst subagent to assess …" |

## Project structure

```
Claude-Reusable-Toolkit/
├── .claude-plugin/
│   └── plugin.json     # Plugin manifest: name, version, description, author
├── skills/             # One subfolder per Skill, each containing a SKILL.md
├── agents/             # One .md file per Subagent
├── CLAUDE.md           # Instructions Claude Code follows when working in this repo
├── README.md           # This file
└── .gitignore          # Files Git should not track
```

### Adding a Skill (later)

Create a folder under `skills/` named after the skill, containing a `SKILL.md`:

```
skills/
└── my-skill/
    └── SKILL.md
```

### Adding a Subagent (later)

Create one Markdown file per subagent directly inside `agents/`:

```
agents/
└── my-agent.md
```

> Every `.md` file in `agents/` is treated as a subagent, so don't put notes or READMEs there.

## Versioning

The version in `.claude-plugin/plugin.json` follows [semantic versioning](https://semver.org/): `MAJOR.MINOR.PATCH`. Bump it whenever you share a new release.

## License

This project is released under the [MIT License](LICENSE). You may use, copy, modify and distribute it, provided the copyright notice and permission notice in the `LICENSE` file are included in all copies or substantial portions of the software.
