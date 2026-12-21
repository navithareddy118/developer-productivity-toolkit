# Requirement Analysis Report Template

Fill in this layout and display it in the chat. Do not save it as a file. Replace the text in angle brackets. Write "None identified" for any empty section.

Label every item: **[Stated]**, **[Assumption]** or **[Recommendation]**.

---

## Requirement Analysis: <short title>

**Readiness:** <Ready | Needs clarification | Not ready>: <one-line reason>

### 1. Summary
<One or two plain sentences describing what is being asked for.>

### 2. Actors
- <Actor>: <role> **[Stated | Assumption]**

### 3. Functional requirements
*Only stated requirements.*
- **FR-1** **[Stated]** <requirement> (source: "<short quote>")

### 4. Non-functional requirements
*Only stated requirements. Missing qualities go in section 10.*
- **NFR-1** **[Stated]** <requirement> (source: "<short quote>")

### 5. Acceptance criteria
**Stated criteria**
- **AC-1** **[Stated]** <criterion> (testable: <Yes | No, because ...>)

**Proposed criteria**
- **AC-P1** **[Recommendation]** Given <context>, when <action>, then <expected result>.

### 6. Ambiguities and open questions
| # | Issue | Question to ask |
|---|---|---|
| Q1 | <what is unclear> | <specific, answerable question> |

### 7. Edge cases not covered
- <edge case>: <why it matters>

### 8. Dependencies and risks
- **[Stated | Assumption]** <dependency or risk>: <impact>

### 9. Assumptions
*Inferences made during the analysis. Each needs confirmation.*
- **A-1** **[Assumption]** <assumption>

### 10. Recommendations
*Suggestions only. Not requirements until the requirement owner accepts them.*
- **R-1** **[Recommendation]** <suggestion>: <reason>

### 11. Related code (optional)
<Only when analyzing inside a codebase. Otherwise write: "Skipped: no codebase analyzed.">
- `<path/to/file>`: <why it is likely affected> **[Assumption]**
