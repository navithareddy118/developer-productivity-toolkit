# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this project is

A toolkit of reusable Claude Code Skills and Subagents, laid out as a Claude Code plugin so it can be shared with other developers.

## Layout rules

- `.claude-plugin/plugin.json` is the plugin manifest. Keep it valid JSON.
- Skills live in `skills/<skill-name>/SKILL.md`, one folder per skill.
- Subagents live in `agents/<agent-name>.md`, one file per agent. Do not put any other `.md` files in `agents/`.
- Use lowercase, hyphenated names (for example `code-reviewer`).

## Working rules

- The owner is learning: explain each step before making changes.
- Do not install packages or add dependencies unless asked.
- Keep every Skill and Subagent generic and reusable. No company names, client details, credentials or personal information.
- When adding a Skill or Subagent, also list it in `README.md`.
