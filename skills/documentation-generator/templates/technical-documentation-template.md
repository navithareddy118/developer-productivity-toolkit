# Technical Documentation Template

Fill in this layout. Replace text in angle brackets. Omit body sections that do not apply; never fill them with generic text. Use `[TBD: <what is missing>]` where a source does not give the information. If the project has its own format (for example an ADR or design doc template), follow it instead and keep the Documentation notes.

---

**Audience:** <Developer | Tester | End user> | **Sources:** <n> files (see Documentation notes)

# <Component or system name>: Technical Documentation

## Purpose and scope

<What this component or system does, what it is responsible for, and what it is not responsible for.>

## Architecture overview

<A short description of how the parts fit together. Add a diagram only if it reflects relationships visible in the code.>

```mermaid
flowchart LR
  A[<component>] --> B[<component>]
```

## Components

| Component | Location | Responsibility |
|---|---|---|
| <name> | `<path>` | <what it does> |

### <Component name>

- **Responsibility:** <what it does>
- **Public interface:** <key functions, classes, endpoints or events, with signatures>
- **Depends on:** <other components or services>
- **Used by:** <callers>

*Repeat for each important component.*

## Data flow

1. <step: where data enters, how it moves, where it is stored or sent>

## Data model

| Entity / table | Key fields | Notes |
|---|---|---|
| <entity> | `<field>`, `<field>` | <relationships, constraints> |

## Dependencies

| Dependency | Version | Type | Used for |
|---|---|---|---|
| <package or service> | `<version>` | <Runtime / Dev / External service> | <purpose> |

## Configuration

| Key / variable | Default | Description | Read in |
|---|---|---|---|
| `<NAME>` | `<default>` | <description> | `<file:line>` |

## Implementation details

### <Topic, e.g. Caching, Retry logic, Authentication>
<How it is implemented, with short code excerpts and file references.>

## Error handling and logging

<How errors are caught, reported and logged, from the code.>

## Known limitations

- <limitation visible in code: TODO, FIXME, hard-coded limit, unsupported case> (`<file:line>`)

---

## Documentation notes

### Sources
| Source | What it confirmed |
|---|---|
| `<path/to/file:line>` | <what it confirmed> **[Verified]** |

### Missing information
| # | What is missing | Where it is needed | Question to ask / file to check |
|---|---|---|---|
| M1 | <missing item> | <section> | <question> |

### Assumptions
- **A-1** <assumption> (affects: <section>)

### Recommendations
- **R-1** <suggestion>: <reason>
