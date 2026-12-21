# README Template

Fill in this layout. Replace text in angle brackets. Omit sections that do not apply; never fill them with generic text (no License section without a license file). Use `[TBD: <what is missing>]` where a source does not give the information. When updating an existing README, keep its structure and change only what was asked.

Every command must come from the project's real scripts, Makefile, Dockerfile or CI files.

---

**Audience:** <Developer | Tester | End user> | **Sources:** <n> files (see Documentation notes)

# <Project name>

<One paragraph: what the project is, what it does and who it is for.>

## Features

- <feature, only if visible in the code or stated in a source>

## Prerequisites

| Tool | Version | Source |
|---|---|---|
| <runtime, e.g. Node.js> | `<version>` | `<.nvmrc / package.json engines>` |

## Installation

```bash
<clone or download step, if known>
<install command, e.g. npm install>
```

## Configuration

<How to configure the project. Document key names only; never real values.>

| Variable / key | Required | Default | Description |
|---|---|---|---|
| `<NAME>` | Yes | `<default or none>` | <description> |

```bash
<e.g. cp .env.example .env>
```

## Usage

### Run
```bash
<run command>
```

### Build
```bash
<build command>
```

### Test
```bash
<test command>
```

### Example
<A short usage example: a command, an API call or a code snippet that matches the real interface.>

## Project structure

```
<top-level folders and key files only, each with a short comment>
```

## Documentation

- <links to other docs in the repository, if they exist>

## Contributing

<Only if a CONTRIBUTING file or other source describes it.>

## License

<Only if a license file exists. Name the license and link the file.>

---

## Documentation notes

### Sources
| Source | What it confirmed |
|---|---|
| `<path/to/file>` | <e.g. install and test scripts> **[Verified]** |

### Missing information
| # | What is missing | Where it is needed | Question to ask / file to check |
|---|---|---|---|
| M1 | <missing item> | <section> | <question> |

### Assumptions
- **A-1** <assumption> (affects: <section>)

### Recommendations
- **R-1** <suggestion>: <reason>
