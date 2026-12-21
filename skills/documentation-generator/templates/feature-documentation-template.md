# Feature Documentation Template

Fill in this layout. Replace text in angle brackets. Omit body sections that do not apply; never fill them with generic text. Use `[TBD: <what is missing>]` where a source does not give the information. If the project has its own feature doc format, follow it instead and keep the Documentation notes.

---

**Audience:** <Developer | Tester | End user> | **Sources:** <n> files (see Documentation notes)

# <Feature name>

<One or two plain sentences: what the feature does and the problem it solves.>

## Who uses it

| User / role | What they can do |
|---|---|
| <role> | <actions> |

## Before you start

- <precondition, permission or required data>

## How it works

### Main workflow
1. <step: what the user does>
2. <step: what the system does or shows>

### Other flows
- **<flow name, e.g. Cancel before submitting>:** <what happens>

### Errors and messages
| Situation | What the user sees | What to do |
|---|---|---|
| <situation> | "<message text, exactly as in the source>" | <action> |

## Business rules

| # | Rule | Source |
|---|---|---|
| BR-1 | <rule, e.g. Maximum 5 items per order> | `<file:line or requirement ID>` |

## Inputs and outputs

| Field / output | Description | Rules |
|---|---|---|
| <field> | <description> | <required, format, limits> |

## States *(only if the feature has states)*

| State | Meaning | Can move to |
|---|---|---|
| <state> | <meaning> | <next states> |

## Related features and integrations

- <related feature or external system>: <how they connect>

## Implementation notes *(developer audience only)*

| Part | Location | Responsibility |
|---|---|---|
| <component> | `<path>` | <what it does> |

## What to test *(tester audience only)*

- <behavior to verify, tied to a business rule or flow above>

---

## Documentation notes

### Sources
| Source | What it confirmed |
|---|---|
| `<path or requirement ID>` | <what it confirmed> **[Verified]** |

### Missing information
| # | What is missing | Where it is needed | Question to ask / file to check |
|---|---|---|---|
| M1 | <missing item> | <section> | <question> |

*Also list any place where the requirement and the code disagree.*

### Assumptions
- **A-1** <assumption> (affects: <section>)

### Recommendations
- **R-1** <suggestion>: <reason>
