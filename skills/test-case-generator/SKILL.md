---
name: test-case-generator
description: Generate structured, prioritized test cases from a user story, functional requirement, feature description, acceptance criteria or specification. Covers positive, negative, boundary, edge-case and validation scenarios, each with an ID, priority, preconditions, steps, test data and expected result, and flags test scenarios the requirement leaves undefined, keeping stated requirements separate from assumptions and recommendations. Use when the user asks to write, generate, design or derive test cases, test scenarios or a test plan from requirements, or asks what should be tested for a feature.
argument-hint: "[requirement text or file path]"
allowed-tools: Read, Grep, Glob
---

# Test Case Generator

Turn a requirement into a structured set of test cases that a tester can run without guessing. This Skill is read-only: it never creates, edits or deletes files, and it never modifies application source code.

## Input

The requirement may arrive as pasted text, a file path, or as arguments: $ARGUMENTS

- If it is a file path, read the file.
- If no requirement is provided, ask the user for it and stop.
- If the user names a test case ID prefix (for example `LOGIN`), use it. Otherwise use `TC`.
- If the requirement is too vague to test (no observable behavior at all), say so, list the questions that must be answered first, and generate only the test cases that can be justified.

## Source labels (mandatory)

Every test case and every finding carries exactly one label, based on where its **expected result** comes from:

| Label | Meaning |
|---|---|
| **[Stated]** | The expected result follows directly from the requirement. Cite the source (quote or requirement ID). |
| **[Assumption]** | The scenario is reasonable, but its expected result is inferred, not written. The tester must confirm it before relying on it. |
| **[Recommendation]** | An extra test you suggest for quality or risk reasons that the requirement does not ask for. |

Never present an inferred expected result as **[Stated]**. When unsure, use **[Assumption]**. A test case is only as certain as its expected result.

## Steps

1. **Read the whole requirement.** Restate the feature under test in one or two plain sentences.
2. **List the testable items.** Number each stated requirement or acceptance criterion (REQ-1, REQ-2...). Reuse IDs the requirement already has.
3. **Identify inputs, rules and states:** fields, data types, limits, formats, business rules, user roles and system states mentioned or implied.
4. **Design test cases** for each testable item, using the techniques in [references/test-design-checklist.md](references/test-design-checklist.md):
   - **Positive**: valid input and the main flow work as specified.
   - **Negative**: invalid input, wrong actions or missing permissions are handled correctly.
   - **Boundary**: values at, just below and just above each limit.
   - **Edge case**: unusual but possible conditions (empty, duplicates, concurrency, interruptions).
   - **Validation**: field rules, formats, required fields and error messages.
5. **Assign each test case** an ID (`<PREFIX>-001`, `<PREFIX>-002`...), a type, a priority (High, Medium or Low, using the rules in the checklist), a source label and a traceability link to the REQ it covers.
6. **Write each test case completely:** preconditions, numbered steps, concrete test data and an observable expected result. One test case checks one behavior.
7. **Build the coverage matrix.** Every REQ must map to at least one test case. Flag any REQ with no positive or no negative test.
8. **Identify missing test scenarios:** behavior the requirement does not define, so no expected result can be stated (for example "what happens after 5 failed attempts?"). Turn each into a specific question.
9. **Optional: look at related code.** Only when working inside a codebase and it helps (for example, to find an existing field limit or validation rule). Search read-only with Glob, Grep and Read. Anything learned from code is **[Assumption]**, because code shows current behavior, not required behavior. Skip this step when there is no codebase, and say so.
10. **Write the report** in the chat using [templates/test-case-report-template.md](templates/test-case-report-template.md).

## Rules

- Display the report in the chat only. Do not save it to a file unless the user explicitly asks.
- Never modify application source code or any other file.
- Never invent requirements. A gap becomes a missing scenario or an Assumption, not a stated expected result.
- Use concrete test data (actual values, not "a valid email"). Use obviously fictional data only: `user@example.com`, `Test User`, `+1-555-0100`, test card numbers. Never use real personal data, real credentials or real company names.
- Expected results must be observable and pass/fail (a message, a page, a stored value, a status), never "works correctly".
- Avoid duplicate test cases. Combine data variations of one behavior into one test case with a data table when that is clearer.
- Scale to the input: a small story may need 8 to 15 test cases; a large specification may need more. If more than about 40 test cases are needed, generate the High priority ones in full, list the rest in the summary table, and offer to expand them.
- Write "None identified" for any empty section rather than padding it.
