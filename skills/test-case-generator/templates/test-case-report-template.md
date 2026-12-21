# Test Case Report Template

Fill in this layout and display it in the chat. Do not save it as a file unless the user asks. Replace the text in angle brackets. Write "None identified" for any empty section.

Label every test case and finding: **[Stated]**, **[Assumption]** or **[Recommendation]**.

---

## Test Cases: <feature name>

**Test readiness:** <Ready | Partially testable | Not testable>: <one-line reason>
**Totals:** <n> test cases: <n> High, <n> Medium, <n> Low | <n> [Stated], <n> [Assumption], <n> [Recommendation]

### 1. Feature under test
<One or two plain sentences describing what is being tested.>

### 2. Requirements in scope
| ID | Requirement | Source |
|---|---|---|
| REQ-1 | <requirement> | "<short quote>" |

### 3. Test case summary
| ID | Title | Type | Priority | Label | Covers |
|---|---|---|---|---|---|
| <PREFIX>-001 | <short title> | Positive | High | [Stated] | REQ-1 |

*Type is one of: Positive, Negative, Boundary, Edge case, Validation.*

### 4. Detailed test cases

#### <PREFIX>-001: <short title>
**Type:** <type> | **Priority:** <High/Medium/Low> | **Label:** <[Stated]/[Assumption]/[Recommendation]> | **Covers:** <REQ-n>

**Preconditions**
- <system state, user role, existing data>

**Test data**
- <field>: `<value>`

**Steps**
1. <action>
2. <action>

**Expected result**
- <observable outcome: message, page, stored value, status>

*Repeat the block for each test case. When one behavior is checked with several values, add a data table:*

| Input | Expected result |
|---|---|
| `<value>` | <outcome> |

### 5. Coverage matrix
| Requirement | Positive | Negative | Boundary | Edge case | Validation | Gap? |
|---|---|---|---|---|---|---|
| REQ-1 | <PREFIX>-001 | <PREFIX>-004 | - | - | <PREFIX>-007 | <No / what is missing> |

### 6. Missing test scenarios
*Behavior the requirement does not define, so no expected result can be stated yet.*
| # | Scenario | Why it matters | Question to ask |
|---|---|---|---|
| M1 | <scenario> | <risk if untested> | <specific, answerable question> |

### 7. Assumptions
*Inferences behind [Assumption] test cases. Each needs confirmation.*
- **A-1** <assumption> (affects: <PREFIX>-00n)

### 8. Recommendations
*Extra testing suggestions. Not requirements.*
- **R-1** <suggestion>: <reason>

### 9. Related code (optional)
<Only when working inside a codebase. Otherwise write: "Skipped: no codebase analyzed.">
- `<path/to/file>`: <what it revealed, e.g. a field limit> **[Assumption]**
